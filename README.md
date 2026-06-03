# رفع مشکل عدم راه‌اندازی vCenter Server 7.0.3 پس از Reboot

## خلاصه مشکل

پس از restart سرور فیزیکی که روی آن ESXi نصب بود، vCenter Server 7.0.3 بالا نمی‌آمد و سرویس `vmware-vpostgres` (دیتابیس اصلی vCenter) fail می‌شد.

---

## محیط

- **سخت‌افزار:** سرور فیزیکی
- **Hypervisor:** VMware ESXi
- **vCenter Version:** 7.0.3
- **Hostname:** `vcenter.sanganmine.local`
- **IP:** `172.16.40.11`

---

## علائم اولیه

```bash
service-control --start --all
# خطا:
# Failed to start vmware-vpostgres services. Error: A system error occurred.
```

---

## مراحل عیب‌یابی و رفع مشکل

### مرحله ۱ - تشخیص مشکل اصلی (vmware-vpostgres)

با اجرای دستی PostgreSQL مشخص شد که سرویس اصلاً شروع به اجرا نمی‌کند:

```bash
service-control --status vmware-vpostgres
# Stopped

sudo -u vpostgres /opt/vmware/vpostgres/current/bin/pg_ctl \
  -D /storage/db/vpostgres \
  -l /var/log/vmware/vpostgres/postgresql.log \
  start
```

لاگ vmon نشان داد که pre-start script بعد از ۵ دقیقه timeout می‌شود:

```
vmware-vpostgres-prestart SysProcess exec timed out. Force kill.
Service pre-start command failed with exit code 1.
```

---

### مرحله ۲ - شناسایی علت اصلی (TRUSTED_ROOT_CRLS Bloat)

بررسی لاگ vmon نشان داد که pre-start script روی این خط hang می‌کند:

```
Grabbing alias list for store TRUSTED_ROOT_CRLS, attempt 1
```

بررسی تعداد entry های این store:

```bash
/usr/lib/vmware-vmafd/bin/vecs-cli entry list --store TRUSTED_ROOT_CRLS | grep "^Alias" | wc -l
# 3139
```

**ریشه مشکل:** یک bug شناخته‌شده در vCenter 7.x وجود دارد که با هر restart، CRL (Certificate Revocation List) های جدید به store اضافه می‌شوند بدون اینکه قدیمی‌ها پاک شوند. با انباشته شدن ۳۱۳۹ entry، pre-start script هنگام enumerate کردن آن‌ها کاملاً کند شده و timeout می‌خورد.

---

### مرحله ۳ - پاکسازی TRUSTED_ROOT_CRLS از طریق SQLite

چون `vecs-cli` با این تعداد entry خودش hang می‌کرد، مستقیماً از طریق دیتابیس SQLite اقدام کردیم:

```bash
# پیدا کردن دیتابیس
find /storage -name "*.db" 2>/dev/null
# /storage/db/vmware-vmafd/afd.db

# پیدا کردن StoreID مربوط به TRUSTED_ROOT_CRLS
sqlite3 /storage/db/vmware-vmafd/afd.db "SELECT StoreID, StoreName FROM StoreTable;"
# 3|TRUSTED_ROOT_CRLS

# تأیید تعداد
sqlite3 /storage/db/vmware-vmafd/afd.db "SELECT COUNT(*) FROM CertTable WHERE StoreID=3;"
# 3139

# stop کردن vmafdd برای unlock شدن دیتابیس
service-control --stop vmafdd

# پاکسازی یکجا
sqlite3 /storage/db/vmware-vmafd/afd.db "DELETE FROM CertTable WHERE StoreID=3;"

# تأیید
sqlite3 /storage/db/vmware-vmafd/afd.db "SELECT COUNT(*) FROM CertTable WHERE StoreID=3;"
# 0

# راه‌اندازی مجدد vmafdd
service-control --start vmafdd
```

---

### مرحله ۴ - رفع مشکل CRL File برای PostgreSQL

پس از پاکسازی، PostgreSQL با خطای زیر fail می‌شد:

```
FATAL: could not load SSL certificate revocation list file
"/storage/db/vpostgres_ssl/root_crl.pem": no SSL error reported
```

فایل `root_crl.pem` خالی یا معتبر نبود. راه حل: غیرفعال کردن CRL در تنظیمات PostgreSQL:

```bash
# غیرفعال کردن ssl_crl_file
sed -i "s|ssl_crl_file = '/storage/db/vpostgres_ssl/root_crl.pem'|ssl_crl_file = ''|g" \
  /storage/db/vpostgres/postgresql.conf

# راه‌اندازی سرویس
service-control --start vmware-vpostgres
# Successfully started service vmware-vpostgres
```

---

### مرحله ۵ - رفع مشکل SSL Certificate (hostname mismatch)

پس از بالا آمدن PostgreSQL، سرویس `vmware-vpxd` با خطای زیر fail می‌شد:

```
Host name does not match the subject name(s) in certificate
ExpectedPeerName: localhost
```

بررسی نشان داد certificate فعلی فقط برای `vcenter.sanganmine.local` صادر شده و شامل `localhost` نیست:

```bash
/usr/lib/vmware-vmafd/bin/vecs-cli entry list --store MACHINE_SSL_CERT --text | grep -E "DNS:|IP Address:"
# DNS:vcenter.sanganmine.local
```

**راه حل:** regenerate کردن Machine SSL Certificate با اضافه کردن `localhost` و `127.0.0.1`:

```bash
/usr/lib/vmware-vmca/bin/certificate-manager
# Option 3: Replace Machine SSL certificate with VMCA Certificate
# Hostname: vcenter.sanganmine.local,localhost
# IPAddress: 172.16.40.11,127.0.0.1
```

---

### مرحله ۶ - راه‌اندازی نهایی همه سرویس‌ها

```bash
service-control --start --all
# (چند بار تکرار شد تا همه سرویس‌ها بالا آمدند)
# Successfully started profile: ALL.
```

---

## نتیجه

vCenter Server کاملاً بازیابی شد و از طریق `https://172.16.40.11` قابل دسترس است.

---

## خلاصه علل مشکل

| مشکل | علت | راه حل |
|------|-----|--------|
| vmware-vpostgres start نمی‌شد | انباشت ۳۱۳۹ CRL در TRUSTED_ROOT_CRLS | پاکسازی مستقیم از SQLite |
| PostgreSQL با خطای CRL file | فایل root_crl.pem معتبر نبود | غیرفعال کردن ssl_crl_file در postgresql.conf |
| vmware-vpxd crash می‌کرد | Certificate فاقد localhost بود | Regenerate با hostname=localhost |

---

## نکات مهم برای جلوگیری از تکرار

1. **CRL Bloat:** این یک bug شناخته‌شده در vCenter 7.x است. VMware KB [KB89193](https://kb.vmware.com/s/article/89193) این مشکل را پوشش می‌دهد. توصیه می‌شود به‌روزرسانی به نسخه‌های جدیدتر انجام شود.

2. **Certificate:** هنگام regenerate کردن Machine SSL Certificate، همیشه `localhost` و `127.0.0.1` را به لیست hostname/IP اضافه کنید.

3. **Monitoring:** فضای `/storage/log` را مانیتور کنید (در این مورد ۶۹٪ پر بود).
