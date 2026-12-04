# دليل تفعيل Secure Boot على Arch Linux (ASUS ROG Strix G16 + CachyOS + NVIDIA Open + sbctl)

مذكرة توثيقية وعملية شاملة تسرد **بالترتيب الزمني الكامل** رحلة الانتقال إلى كيرنل `linux-cachyos` وتعريف NVIDIA الموقّع مسبقاً، مروراً بإنقاذ النظام عبر `chroot` من Fedora عند تعطل التحديث، وتفعيل **UEFI Secure Boot** باستخدام **`sbctl`** لتشغيل أنظمة **Windows** و **Easy Anti-Cheat (Fortnite)** بجانب Linux دون تعطيل الحماية، وصولاً إلى استعادة مدخل إقلاع **Windows Boot Manager** داخل **GRUB** على جهاز **ASUS ROG Strix G16 (`G615JMR`)**.

> [!NOTE]
> جميع الخطوات والأوامر الواردة في هذا الدليل تم تطبيقها واختبارها عملياً على الجهاز المذكور مع بقاء الإقلاع الثلاثي (**Arch Linux** + **Windows** + **Fedora**) عاملاً بالكامل تحت وضع **Secure Boot**.

---

## فهرس المحتويات

- [نظرة عامة ومخطط أقسام الهارد NVMe](#نظرة-عامة-ومخطط-أقسام-الهارد-nvme)
- [المرحلة الأولى: تغيير الكيرنل وتعريف NVIDIA](#المرحلة-الأولى-تغيير-الكيرنل-وتعريف-nvidia)
- [المرحلة الثانية: طوارئ إنقاذ النظام من Fedora عبر chroot](#المرحلة-الثانية-طوارئ-إنقاذ-النظام-من-fedora-عبر-chroot)
- [المرحلة الثالثة: إعداد sbctl وتفعيل Secure Boot](#المرحلة-الثالثة-إعداد-sbctl-وتفعيل-secure-boot)
- [المرحلة الرابعة: استعادة بوت Windows في GRUB](#المرحلة-الرابعة-استعادة-بوت-windows-في-grub)
- [مرجع سريع لأوامر التشخيص](#مرجع-سريع-لأوامر-التشخيص)

---

## نظرة عامة ومخطط أقسام الهارد NVMe

### مواصفات بيئة العمل

| المكوّن | التفاصيل |
| :--- | :--- |
| **الجهاز** | ASUS ROG Strix G16 (`G615JMR`) |
| **المعالج (CPU)** | Intel Core i7-14650HX (مع معالج رسوميات مدمج Intel UHD Graphics) |
| **كارت الشاشة (GPU)** | NVIDIA GeForce RTX 5060 Laptop GPU (معمارية Blackwell) |
| **الأنظمة المثبتة** | Arch Linux + Windows + Fedora (UEFI Multi-Boot + TPM 2.0) |
| **الكيرنل المستهدف** | `linux-cachyos` + `linux-cachyos-headers` |
| **تعريف NVIDIA** | `linux-cachyos-nvidia-open` (مبني وموقّع مسبقاً للكيرنل) |
| **محمل الإقلاع** | GRUB 2 (`x86_64-efi` مع `--disable-shim-lock`) |
| **إدارة مفاتيح Secure Boot** | `sbctl` (مع شهادات Microsoft عبر `--microsoft`) |

### مخطط أقسام القرص (`/dev/nvme0n1`)

> [!IMPORTANT]
> تحقق دائماً من أسماء وأرقام الأقسام على جهازك عبر `lsblk -f` قبل تنفيذ أي أمر `mount` أو `chroot`.

| القسم | الحجم | نظام الملفات | التسمية / الوظيفة |
| :--- | :--- | :--- | :--- |
| `/dev/nvme0n1p1` | `260M` | `vfat` (FAT32) | `SYSTEM` — قسم إقلاع Windows (`EFI System Partition`) |
| `/dev/nvme0n1p3` | `478.1G` | `ntfs` | `OS` — قسم نظام Windows الأساسي |
| `/dev/nvme0n1p5` | `68.6G` | `btrfs` | `fedora` — قسم جذر نظام Fedora (مستخدم كبيئة إنقاذ) |
| `/dev/nvme0n1p6` | `1G` | `vfat` (FAT32) | قسم `/boot` الخاص بـ Arch Linux و GRUB (`ESP`) |
| `/dev/nvme0n1p7` | `374.5G` | `ext4` | قسم الجذر `/` الخاص بنظام Arch Linux |

لعرض المخطط والتأكد منه في الطرفية:

```bash
lsblk -f
```

---

## المرحلة الأولى: تغيير الكيرنل وتعريف NVIDIA

### لماذا ننتقل من `nvidia-open-dkms` إلى `linux-cachyos-nvidia-open`؟

1. **توافق Secure Boot و Easy Anti-Cheat (Fortnite):** ألعاب مثل **Fortnite** وأنظمة الحماية مثل **Easy Anti-Cheat** على Windows تفرض تفعيل **Secure Boot** و **TPM 2.0**. إبقاء Secure Boot مفعّلاً بشكل دائم على الجهاز يمنع الحاجة لتعديله من البايوس عند التبديل بين Windows و Linux.
2. **مشكلة DKMS مع Kernel Lockdown:** عند تفعيل Secure Boot، يرفض الكيرنل تحميل أي وحدة نواة غير موقّعة. حزمة `nvidia-open-dkms` تبني التعريف محلياً دون توقيع تلقائي متكامل مع مفاتيح `sbctl`، مما يؤدي إلى فشل تحميل التعريف أو تعارض التبعيات عند الترقية.
3. **حل CachyOS ودعم RTX 50-series:** كروت Blackwell (مثل RTX 5060) تتطلب وحدات `nvidia-open`. مستودعات CachyOS توفّر كيرنل `linux-cachyos` مع الحزمة الجاهزة **`linux-cachyos-nvidia-open`** المبنية والمطابقة تماماً لإصدار الكيرنل، فتتجنب تعارضات DKMS تماماً.

### 1. التأكد من تفعيل مستودعات CachyOS

تأكد من وجود مستودعات CachyOS في `/etc/pacman.conf` قبل `[core]`:

```ini
[cachyos-v3]
Include = /etc/pacman.d/cachyos-v3-mirrorlist

[cachyos-core-v3]
Include = /etc/pacman.d/cachyos-core-v3-mirrorlist

[cachyos-extra-v3]
Include = /etc/pacman.d/cachyos-extra-v3-mirrorlist

[cachyos]
Include = /etc/pacman.d/cachyos-mirrorlist
```

### 2. إزالة حزمة `nvidia-open-dkms` المتعارضة

قبل تثبيت حزمة CachyOS الموقّعة مسبقاً، أزل `nvidia-open-dkms` لتفادي تعارض الملفات والتبعيات دون كسر الحزم المعتمدة على `nvidia-utils`:

```bash
sudo pacman -Rdd nvidia-open-dkms
```

### 3. تثبيت `linux-cachyos` و `linux-cachyos-nvidia-open` و `sbctl` و `os-prober`

```bash
sudo pacman -Syu linux-cachyos linux-cachyos-headers linux-cachyos-nvidia-open sbctl os-prober ntfs-3g
```

### 4. إعداد وحدات NVIDIA ومعاملات GRUB

- تأكد في `/etc/mkinitcpio.conf` من وجود وحدات NVIDIA داخل `MODULES`:

```bash
MODULES=(btrfs nvidia nvidia_modeset nvidia_uvm nvidia_drm)
```

- وتأكد في `/etc/default/grub` من وجود معاملات الإقلاع ضمن `GRUB_CMDLINE_LINUX_DEFAULT`:

```text
nvidia-drm.modeset=1 nvidia_drm.fbdev=1
```

- أعد تثبيت GRUB بالعلم `--disable-shim-lock` وتضمين وحدة `tpm` ليكون متوافقاً مع التوقيع المباشر عبر `sbctl`:

```bash
sudo grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --modules="tpm" --disable-shim-lock
```

---

## المرحلة الثانية: طوارئ إنقاذ النظام من Fedora عبر chroot

في حال انقطع تحديث الكيرنل أو تعريف NVIDIA في المنتصف (أو فشل الإقلاع بسبب نقص `vmlinuz-linux-cachyos` أو `initramfs-linux-cachyos.img`)، لا داعي لإعادة التثبيت؛ يمكنك الإقلاع إلى **Fedora** المثبّت على `/dev/nvme0n1p5` (وهو يعمل مباشرة حتى مع Secure Boot) لإصلاح Arch Linux عبر `chroot`.

### 1. تركيب أقسام Arch على `/mnt`

افتح الطرفية في Fedora وتأكد من الأقسام عبر `lsblk -f`، ثم نفّذ:

```bash
sudo mount /dev/nvme0n1p7 /mnt
sudo mount /dev/nvme0n1p6 /mnt/boot
```

### 2. ربط أنظمة الملفات الوهمية ونسخ إعدادات DNS

اربط `/proc` و `/sys` و `/dev` و `/run` وانسخ `/etc/resolv.conf` ليعمل الإنترنت داخل بيئة `chroot`:

```bash
sudo mount -t proc /proc /mnt/proc
sudo mount --rbind /sys /mnt/sys
sudo mount --make-rslave /mnt/sys
sudo mount --rbind /dev /mnt/dev
sudo mount --make-rslave /mnt/dev
sudo mount --rbind /run /mnt/run
sudo cp -L /etc/resolv.conf /mnt/etc/resolv.conf
```

> [!TIP]
> إذا كنت تقلع من فلاشة **Arch Live USB** بدلاً من Fedora، يمكنك استبدال خطوة الربط اليدوي والدخول مباشرة بأمر واحد: `arch-chroot /mnt`.

### 3. الدخول إلى بيئة `chroot` وإعادة تثبيت الكيرنل والتعريف

ادخل إلى نظام Arch:

```bash
sudo chroot /mnt /bin/bash
```

ثم نفّذ خطوات الإصلاح بالترتيب:

```bash
# 1. حذف ملف القفل إذا تركه التحديث المنقطع خلفه
rm -f /var/lib/pacman/db.lck

# 2. إعادة تثبيت الكيرنل وتعريف NVIDIA الموقّع بالكامل
pacman -S --noconfirm linux-cachyos linux-cachyos-headers linux-cachyos-nvidia-open

# 3. إعادة بناء صور initramfs لجميع الكيرنلات
mkinitcpio -P

# 4. إعادة توليد إعدادات GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

*(ملاحظة: بعد إعداد `sbctl` في المرحلة الثالثة، احرص في أي عملية إنقاذ مستقبلية على تشغيل `sbctl sign-all && sbctl verify` قبل الخروج من `chroot` لضمان توقيع الملفات المستعادة).*

### 4. الخروج من `chroot` وفك الربط وإعادة التشغيل

```bash
exit
sudo umount -R /mnt
sudo reboot
```

---

## المرحلة الثالثة: إعداد sbctl وتفعيل Secure Boot

### 1. إنشاء مفاتيح `sbctl` وفحص الملفات

بعد الإقلاع المستقر إلى Arch Linux بكيرنل `linux-cachyos`، أنشئ مفاتيح Secure Boot الخاصة بك (PK, KEK, db) وافحص الملفات التي تحتاج توقيعاً:

```bash
sudo sbctl status
sudo sbctl create-keys
sudo sbctl verify
```

### 2. توقيع ملفات GRUB و EFI والكيرنل

استخدم العلم **`-s`** (`--save`) لتسجيل الملفات في قاعدة بيانات `sbctl` بحيث تتولى خطافات Pacman (`/usr/share/libalpm/hooks/zz-sbctl.hook`) و `mkinitcpio` إعادة التوقيع تلقائياً عند كل تحديث مستقبلي:

```bash
# توقيع ملفات GRUB و EFI
sudo sbctl sign -s /boot/EFI/GRUB/grubx64.efi
sudo sbctl sign -s /boot/EFI/BOOT/BOOTX64.EFI
sudo sbctl sign -s /boot/grub/x86_64-efi/core.efi
sudo sbctl sign -s /boot/grub/x86_64-efi/grub.efi

# توقيع كيرنل CachyOS (والكيرنل القياسي كخيار احتياطي)
sudo sbctl sign -s /boot/vmlinuz-linux-cachyos
sudo sbctl sign -s /boot/vmlinuz-linux
```

تأكد من حفظ وتوقيع كافة الملفات بنجاح:

```bash
sudo sbctl list-files
sudo sbctl verify
```

### 3. إعداد بايوس ASUS ROG (وضع Setup Mode)

أعد التشغيل إلى إعدادات البايوس:

```bash
systemctl reboot --firmware-setup
```

*(أو اضغط `F2` عند بدء التشغيل)*، ثم اتبع المسار التالي بدقة:

1. اضغط **`F7`** للدخول إلى **Advanced Mode**.
2. انتقل إلى **`Security`** ← **`Secure Boot`**.
3. تأكد أن **`OS Type`** مضبوط على **`Windows UEFI mode`**.
4. **أبقِ `Secure Boot Control` مغلقاً مؤقتاً (`Disabled`)** في هذه الخطوة.
5. ادخل إلى **`Key Management`** ← اختر **`Reset To Setup Mode`** وأكّد المسح.
6. اضغط **`F10`** (`Save & Exit`) للعودة إلى Arch Linux.

### 4. تسجيل المفاتيح مع شهادات مايكروسوفت

> [!CAUTION]
> **لماذا `--microsoft` إلزامي؟**
> تمرير `--microsoft` يدمج شهادات Microsoft (KEK و db) بجانب مفاتيحك الخاصة. بدونها سيفشل إقلاع **Windows Boot Manager** (وبالتالي لن تعمل ألعاب **Easy Anti-Cheat / Fortnite**) وكذلك **Fedora (`shimx64.efi`)**، كما أن العديد من تعريفات **UEFI / GOP Option ROM** لكروت الشاشة على اللابتوب موقّعة بشهادة Microsoft Third Party UEFI CA وحذفها قد يسبب شاشة سوداء قبل الإقلاع.

بعد الدخول إلى Arch Linux، تأكد أن `Setup Mode` مفعّل ثم سجّل المفاتيح:

```bash
sudo sbctl status
sudo sbctl enroll-keys --microsoft
```

### 5. التفعيل النهائي لـ Secure Boot والتحقق

1. ادخل إلى البايوس مرة أخرى عبر **`F2`** ← **`F7`** ← **`Security`** ← **`Secure Boot`**.
2. غيّر **`Secure Boot Control`** إلى **`Enabled`**.
3. تأكد من تحوّل الوضع في `Key Management` إلى **`User Mode`**.
4. اضغط **`F10`** (`Save & Exit`) وأقلع إلى Arch Linux.

تحقق من نجاح التفعيل الكامل وعمل تعريف NVIDIA:

```bash
sudo sbctl status
bootctl status | grep -i "Secure Boot"
nvidia-smi
```

مثال لمخرجات `sudo sbctl status` السليمة:

```text
Installed:      ✓ sbctl is installed
Owner GUID:     <your-owner-guid>
Setup Mode:     ✓ Disabled
Secure Boot:    ✓ Enabled
Vendor Keys:    microsoft
```

---

## المرحلة الرابعة: استعادة بوت Windows في GRUB

بعد إعادة بناء إعدادات GRUB أو عزل أقسام EFI، قد لا يظهر خيار **Windows Boot Manager** تلقائياً إذا لم يكن قسم EFI الخاص بالويندوز (`/dev/nvme0n1p1`) مُركّباً وقت تشغيل `grub-mkconfig`.

### 1. التأكد من تثبيت `os-prober` وتفعيله في `/etc/default/grub`

تحقق من تثبيت الحزمة:

```bash
pacman -Q os-prober
```

افتح `/etc/default/grub` وتأكد من وجود السطر التالي غير معلّق (بدون `#`):

```text
GRUB_DISABLE_OS_PROBER=false
```

### 2. عمل `mount` مؤقت لقسم إقلاع الويندوز وتحديث GRUB

ركّب `/dev/nvme0n1p1` بوضع القراءة فقط (`-o ro`) على `/mnt/win-efi` ثم أعد توليد ملف إعدادات GRUB:

```bash
sudo mkdir -p /mnt/win-efi
sudo mount -o ro /dev/nvme0n1p1 /mnt/win-efi
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

تأكد من ظهور السطر التالي في مخرجات `grub-mkconfig`:

```text
Found Windows Boot Manager on /dev/nvme0n1p1@/EFI/Microsoft/Boot/bootmgfw.efi
```

### 3. فك الربط وحذف المجلد المؤقت

```bash
sudo umount /mnt/win-efi
sudo rmdir /mnt/win-efi
```

بذلك تكون جميع الأنظمة (**Arch Linux** بكيرنل `linux-cachyos` وتعريف `nvidia-open` الموقّع، و **Windows**، و **Fedora**) متاحة من قائمة GRUB وتعمل بسلاسة مع تفعيل **Secure Boot**.

---

## مرجع سريع لأوامر التشخيص

| الأمر | الغرض |
| :--- | :--- |
| `sudo sbctl status` | التحقق من حالة Secure Boot و Setup Mode و Vendor Keys |
| `sudo sbctl verify` | التأكد من توقيع جميع ملفات EFI والكيرنل في `/boot` |
| `sudo sbctl list-files` | عرض قائمة الملفات المحفوظة لإعادة التوقيع التلقائي |
| `sudo sbctl sign-all` | إعادة توقيع جميع الملفات المسجّلة يدوياً |
| `bootctl status` | التحقق من حالة `Secure Boot` على مستوى systemd/UEFI |
| `efibootmgr -v` | عرض مدخلات وترتيب الإقلاع في UEFI |
| `nvidia-smi` | التحقق من تحميل تعريف `nvidia-open` وعمل كارت RTX 5060 |
