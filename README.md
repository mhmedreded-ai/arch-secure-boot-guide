# دليل تفعيل Secure Boot على Arch Linux (ASUS ROG Strix G16 + CachyOS + NVIDIA Open + sbctl)

مذكرة توثيقية وعملية شاملة توثّق رحلة تفعيل **UEFI Secure Boot** بنجاح على نظام **Arch Linux** في بيئة إقلاع متعدد (**Arch Linux** + **Windows** + **Fedora**) على جهاز **ASUS ROG Strix G16 (`G615JMR`)** باستخدام كيرنل `linux-cachyos`، وتعريف كارت الشاشة الموقّع `linux-cachyos-nvidia-open`، ومحمل الإقلاع **GRUB**، وأداة **`sbctl`**.

> [!NOTE]
> تم اختبار جميع الخطوات والأوامر الواردة في هذا الدليل عملياً على الجهاز المذكور مع الحفاظ على عمل إقلاع **Windows Boot Manager** و **Fedora Linux** بشكل كامل تحت وضع **Secure Boot**.

---

## فهرس المحتويات

- [بيئة العمل ومخطط الأقسام](#بيئة-العمل-ومخطط-الأقسام)
- [1. تثبيت كيرنل `linux-cachyos` وتعريف NVIDIA الموقّع و `sbctl` و `os-prober`](#1-تثبيت-كيرنل-linux-cachyos-وتعريف-nvidia-الموقع-و-sbctl-و-os-prober)
- [2. إنشاء مفاتيح `sbctl` وتوقيع ملفات EFI والكيرنل](#2-إنشاء-مفاتيح-sbctl-وتوقيع-ملفات-efi-والكيرنل)
- [3. إعداد بايوس ASUS ROG Strix G16 وتسجيل المفاتيح وتفعيل Secure Boot](#3-إعداد-بايوس-asus-rog-strix-g16-وتسجيل-المفاتيح-وتفعيل-secure-boot)
- [4. استعادة بوت Windows في GRUB](#4-استعادة-بوت-windows-في-grub)
- [5. قسم الطوارئ: استعادة النظام عبر `chroot` من Fedora أو Live USB](#5-قسم-الطوارئ-استعادة-النظام-عبر-chroot-من-fedora-أو-live-usb)
- [6. مرجع سريع لأوامر التشخيص](#6-مرجع-سريع-لأوامر-التشخيص)

---

## بيئة العمل ومخطط الأقسام

### مواصفات الجهاز والنظام

| المكوّن | التفاصيل |
| :--- | :--- |
| **الجهاز** | ASUS ROG Strix G16 (`G615JMR`) |
| **المعالج (CPU)** | Intel Core i7-14650HX (مع معالج رسوميات مدمج Intel UHD Graphics) |
| **كارت الشاشة (GPU)** | NVIDIA GeForce RTX 5060 Laptop GPU (معمارية Blackwell) |
| **النظام الأساسي** | Arch Linux (UEFI + TPM 2.0) |
| **الكيرنل** | `linux-cachyos` + `linux-cachyos-headers` |
| **تعريف NVIDIA** | `linux-cachyos-nvidia-open` |
| **محمل الإقلاع** | GRUB 2 (`x86_64-efi` مع `--disable-shim-lock`) |
| **إدارة مفاتيح Secure Boot** | `sbctl` (مع شهادات Microsoft مدمجة `--microsoft`) |

### مخطط أقسام التخزين (`/dev/nvme0n1`)

> [!IMPORTANT]
> تأكد دائماً من أسماء الأقسام على جهازك قبل تنفيذ أي أمر تعديل أو `mount` باستخدام `lsblk -f`، فقد تختلف أرقام الأقسام من جهاز لآخر.

| القسم | الحجم | نظام الملفات | التسمية / الدور |
| :--- | :--- | :--- | :--- |
| `/dev/nvme0n1p1` | `260M` | `vfat` (FAT32) | `SYSTEM` — قسم إقلاع Windows (`EFI System Partition`) |
| `/dev/nvme0n1p3` | `478.1G` | `ntfs` | `OS` — قسم نظام Windows |
| `/dev/nvme0n1p5` | `68.6G` | `btrfs` | `fedora` — قسم جذر نظام Fedora |
| `/dev/nvme0n1p6` | `1G` | `vfat` (FAT32) | Arch `/boot` (`EFI System Partition` الخاص بـ Arch و GRUB) |
| `/dev/nvme0n1p7` | `374.5G` | `ext4` | Arch `/` (قسم الجذر الأساسي لـ Arch Linux) |

للتحقق من المخطط الحالي في أي وقت:

```bash
lsblk -f
```

---

## 1. تثبيت كيرنل `linux-cachyos` وتعريف NVIDIA الموقّع و `sbctl` و `os-prober`

### لماذا `linux-cachyos` و `linux-cachyos-nvidia-open`؟

1. كروت **NVIDIA RTX 50-series** (مثل RTX 5060) تعتمد على وحدات النواة مفتوحة المصدر (`nvidia-open`) بشكل إلزامي.
2. عند تفعيل **Secure Boot**، يفرض الكيرنل وضع **Kernel Lockdown** ويرفض تحميل أي وحدة نواة (`kernel module`) غير موقّعة. استخدام حزم **DKMS** التقليدية يتطلب إعداد توقيع MOK/DKMS يدوياً عند كل تحديث للكيرنل، بينما توفر مستودعات CachyOS حزمة **`linux-cachyos-nvidia-open`** مبنية ومطابقة تماماً لإصدار الكيرنل وجاهزة للعمل دون تعارضات توقيع.

### التأكد من مستودعات CachyOS في `/etc/pacman.conf`

تأكد من وجود مستودعات CachyOS مفعّلة في `/etc/pacman.conf` (قبل `[core]`):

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

### تثبيت الحزم الأساسية

ثبّت الكيرنل والتعريف وأداة إدارة مفاتيح Secure Boot وأدوات اكتشاف الأنظمة الأخرى:

```bash
sudo pacman -Syu linux-cachyos linux-cachyos-headers linux-cachyos-nvidia-open sbctl os-prober ntfs-3g
```

### إعداد وحدات NVIDIA ومعاملات الإقلاع

- تأكد في `/etc/mkinitcpio.conf` من تضمين وحدات NVIDIA داخل `MODULES` (لضمان تفعيل DRM/KMS مبكراً في `initramfs`):

```bash
MODULES=(btrfs nvidia nvidia_modeset nvidia_uvm nvidia_drm)
```

- وتأكد في `/etc/default/grub` من وجود معاملات نواة NVIDIA ضمن `GRUB_CMDLINE_LINUX_DEFAULT`:

```text
nvidia-drm.modeset=1 nvidia_drm.fbdev=1
```

### تثبيت GRUB بشكل متوافق مع `sbctl` (بدون Shim)

لأن `sbctl` يوقّع ملفات GRUB مباشرة بمفاتيحك الخاصة، يجب تثبيت GRUB مع تعطيل التحقق الخاص بـ Shim (`--disable-shim-lock`) وتضمين وحدة `tpm` في حال الرغبة بدعم TPM2:

```bash
sudo grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --modules="tpm" --disable-shim-lock
```

---

## 2. إنشاء مفاتيح `sbctl` وتوقيع ملفات EFI والكيرنل

### فحص الحالة وإنشاء المفاتيح

ابدأ بفحص حالة `sbctl` ثم أنشئ زوج مفاتيح Secure Boot الخاصة بك (PK, KEK, db):

```bash
sudo sbctl status
sudo sbctl create-keys
```

افحص الملفات الحالية غير الموقّعة في قسم `/boot`:

```bash
sudo sbctl verify
```

### توقيع ملفات GRUB و EFI والكيرنل وحفظها للتوقيع التلقائي

استخدم العلم **`-s`** (`--save`) مع أمر `sbctl sign` لكي تُضاف مسارات الملفات إلى قاعدة بيانات `sbctl`؛ وبذلك يقوم خطّاف باكمان التلقائي (`/usr/share/libalpm/hooks/zz-sbctl.hook`) وخطّاف `mkinitcpio` بإعادة توقيع الكيرنل وملفات EFI تلقائياً بعد كل تحديث مستقبلي:

```bash
# توقيع ملفات GRUB و EFI الأساسية
sudo sbctl sign -s /boot/EFI/GRUB/grubx64.efi
sudo sbctl sign -s /boot/EFI/BOOT/BOOTX64.EFI
sudo sbctl sign -s /boot/grub/x86_64-efi/core.efi
sudo sbctl sign -s /boot/grub/x86_64-efi/grub.efi

# توقيع كيرنل CachyOS
sudo sbctl sign -s /boot/vmlinuz-linux-cachyos

# (اختياري) توقيع الكيرنل القياسي كنسخة احتياطية
sudo sbctl sign -s /boot/vmlinuz-linux
```

تحقق من قائمة الملفات المسجّلة للتوقيع التلقائي وحالة التوقيع:

```bash
sudo sbctl list-files
sudo sbctl verify
```

> [!TIP]
> يجب أن تظهر علامة التحقق الصحيحة (`✓`) بجانب جميع ملفات `.efi` و `vmlinuz-*` قبل الانتقال إلى خطوة البايوس وتسجيل المفاتيح.

---

## 3. إعداد بايوس ASUS ROG Strix G16 وتسجيل المفاتيح وتفعيل Secure Boot

تتم هذه المرحلة على خطوتين في البايوس لضمان الانتقال إلى **Setup Mode** ثم تسجيل المفاتيح من داخل Linux وأخيراً تفعيل **Secure Boot**.

### الخطوة أ: مسح المفاتيح القديمة (Reset To Setup Mode)

1. أعد تشغيل الجهاز مباشرة إلى واجهة UEFI/BIOS:

```bash
systemctl reboot --firmware-setup
```

*(أو اضغط `F2` بشكل متكرر عند إقلاع الجهاز).*

2. اضغط **`F7`** للدخول إلى **Advanced Mode**.
3. انتقل إلى تبويب **`Security`** ← **`Secure Boot`**.
4. تأكد من أن **`OS Type`** مضبوط على **`Windows UEFI mode`**.
5. ادخل إلى **`Key Management`**.
6. اختر **`Reset To Setup Mode`** (أو **`Clear Secure Boot Keys`** حسب إصدار البايوس) ووافق على المسح حتى يتغيّر وضع المفاتيح إلى **Setup Mode**.
7. اضغط **`F10`** لحفظ الإعدادات والخروج (`Save & Exit`) والعودة إلى Arch Linux.

### الخطوة ب: تسجيل المفاتيح مع شهادات Microsoft من داخل Arch

بعد الإقلاع إلى Arch Linux، تأكد أن `Setup Mode` مفعّل (Enabled):

```bash
sudo sbctl status
```

> [!CAUTION]
> **أهمية خيار `--microsoft`:**
> يجب تمرير العلم `--microsoft` عند تسجيل المفاتيح إذا كنت تستخدم إقلاعاً متعدداً أو تعتمد على وحدات/برمجيات UEFI الموقّعة بشهادات Microsoft:
> - بدون شهادات Microsoft، لن يقلع **Windows Boot Manager** ولا **Fedora (`shimx64.efi`)**.
> - الأهم من ذلك على أجهزة اللابتوب الحديثة: بعض تعريفات **GOP / Option ROM** الخاصة بكارت الشاشة (BIOS/UEFI Firmware) موقّعة بمفاتيح Microsoft Third Party UEFI CA، وحذفها قد يؤدي إلى شاشة سوداء عند الإقلاع قبل تحميل النظام.

نفّذ أمر تسجيل المفاتيح مع شهادات مايكروسوفت:

```bash
sudo sbctl enroll-keys --microsoft
```

تحقق من نجاح التسجيل:

```bash
sudo sbctl status
```

### الخطوة ج: تفعيل Secure Boot Control والتحقق النهائي

1. ادخل إلى البايوس مرة أخرى (`systemctl reboot --firmware-setup` أو `F2`).
2. اضغط **`F7`** ← **`Security`** ← **`Secure Boot`**.
3. غيّر خيار **`Secure Boot Control`** إلى **`Enabled`**.
4. تأكد في **`Key Management`** أن الحالة أصبحت **`User Mode`**.
5. اضغط **`F10`** لحفظ الإعدادات والإقلاع إلى Arch Linux.

بعد الدخول إلى Arch Linux، تحقّق من التفعيل الكامل ومن عمل تعريف NVIDIA:

```bash
sudo sbctl status
```

مثال للمخرجات المتوقعة:

```text
Installed:      ✓ sbctl is installed
Owner GUID:     <your-owner-guid>
Setup Mode:     ✓ Disabled
Secure Boot:    ✓ Enabled
Vendor Keys:    microsoft
```

وتحقّق أيضاً عبر `bootctl` و `nvidia-smi`:

```bash
bootctl status | grep -i "Secure Boot"
nvidia-smi
```

---

## 4. استعادة بوت Windows في GRUB

بعد إعادة بناء إعدادات GRUB أو عزل أقسام EFI، قد يختفي خيار **Windows Boot Manager** إذا لم يكن قسم إقلاع الويندوز (`/dev/nvme0n1p1`) مُركّباً (mounted) أثناء تشغيل `grub-mkconfig` أو إذا كان `os-prober` معطّلاً.

### 1. التأكد من تثبيت `os-prober` وتفعيله في GRUB

تأكد من تثبيت الحزمة:

```bash
pacman -Q os-prober
```

افتح `/etc/default/grub` وتأكد من وجود السطر التالي غير معلّق (بدون `#`):

```text
GRUB_DISABLE_OS_PROBER=false
```

### 2. عمل Mount مؤقت لقسم EFI الخاص بـ Windows

أنشئ مجلداً مؤقتاً واربط عليه قسم `/dev/nvme0n1p1` بوضع القراءة فقط (`-o ro`) لتجنب أي تعديل غير مقصود على ملفات الويندوز:

```bash
sudo mkdir -p /mnt/win-efi
sudo mount -o ro /dev/nvme0n1p1 /mnt/win-efi
```

### 3. تحديث إعدادات GRUB والتأكد من التقاط Windows

شغّل `grub-mkconfig` وراقب المخرجات للتأكد من ظهور السطر الخاص بـ Windows Boot Manager:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

المخرج المتوقع يتضمن:

```text
Found Windows Boot Manager on /dev/nvme0n1p1@/EFI/Microsoft/Boot/bootmgfw.efi
```

### 4. فك الربط وحذف المجلد المؤقت

```bash
sudo umount /mnt/win-efi
sudo rmdir /mnt/win-efi
```

> [!NOTE]
> بفضل تسجيل المفاتيح باستخدام `sbctl enroll-keys --microsoft`، سيعمل خيار **Windows Boot Manager** من قائمة GRUB بسلاسة تامة حتى مع تفعيل **Secure Boot**.

---

## 5. قسم الطوارئ: استعادة النظام عبر `chroot` من Fedora أو Live USB

في حال انقطع تحديث الكيرنل بشكل مفاجئ (انقطاع كهرباء، تجمد الجهاز، أو إغلاق التحديث قبل انتهاء `mkinitcpio` وخطّاف التوقيع `sbctl`)، قد لا يجد GRUB ملف `vmlinuz-linux-cachyos` أو `initramfs-linux-cachyos.img`، أو قد يكون الملف غير موقّع فيرفض Secure Boot إقلاعه.

يمكنك استعادة النظام بالكامل خلال دقائق عبر الدخول إلى **Fedora** (الذي يقلع بشكل طبيعي عبر Shim حتى مع تفعيل Secure Boot) أو عبر **Arch Linux Live USB**.

### الخطوة 1: تجهيز نقطة التركيب (`mount`)

بعد الإقلاع إلى Fedora أو Arch Live USB، افتح الطرفية وتحقّق أولاً من أسماء الأقسام:

```bash
lsblk -f
```

ركّب قسم جذر Arch (`/dev/nvme0n1p7`) ثم قسم `/boot` (`/dev/nvme0n1p6`):

```bash
sudo mkdir -p /mnt/arch
sudo mount /dev/nvme0n1p7 /mnt/arch
sudo mount /dev/nvme0n1p6 /mnt/arch/boot
```

### الخطوة 2: الدخول إلى بيئة `chroot`

اختر الطريقة المناسبة لبيئة الإنقاذ التي أقلعت منها:

#### الخيار أ: الدخول من نظام Fedora (ربط أنظمة الملفات الوهمية يدوياً)

```bash
sudo mount -t proc /proc /mnt/arch/proc
sudo mount --rbind /sys /mnt/arch/sys
sudo mount --make-rslave /mnt/arch/sys
sudo mount --rbind /dev /mnt/arch/dev
sudo mount --make-rslave /mnt/arch/dev
sudo mount --rbind /run /mnt/arch/run

# لضمان عمل الإنترنت (DNS) داخل chroot عند تحميل الحزم عبر pacman
sudo cp -L /etc/resolv.conf /mnt/arch/etc/resolv.conf

# الدخول إلى بيئة Arch
sudo chroot /mnt/arch /bin/bash
```

> [!TIP]
> إذا احتجت داخل `chroot` إلى إعادة تشغيل `grub-install` أو التعامل مع متغيرات UEFI، تأكد من ربط `efivarfs` قبل أو داخل الجلسة:
> `mount -t efivarfs efivarfs /sys/firmware/efi/efivars` (في حال لم يكن مربوطاً عبر `--rbind /sys`).

#### الخيار ب: الدخول من Arch Live USB

إذا أقلعت من فلاشة Arch Live، الأمر أسهل عبر أداة `arch-chroot`:

```bash
arch-chroot /mnt/arch
```

### الخطوة 3: إصلاح الحزم وإعادة بناء الكيرنل وتوقيعه داخل `chroot`

نفّذ الأوامر التالية داخل بيئة `chroot` بالترتيب:

```bash
# 1. إزالة ملف القفل إذا تركه التحديث المنقطع خلفه
rm -f /var/lib/pacman/db.lck

# 2. إعادة تثبيت الكيرنل وتعريف NVIDIA الموقّع
pacman -Syu --noconfirm linux-cachyos linux-cachyos-headers linux-cachyos-nvidia-open

# 3. إعادة بناء صور initramfs لجميع الكيرنلات
mkinitcpio -P

# 4. إعادة توقيع جميع ملفات EFI والكيرنل والتحقق منها
sbctl sign-all
sbctl verify

# 5. إعادة توليد ملف إعدادات GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

*(اختياري — فقط إذا تضرّر ملف GRUB EFI نفسه في `/boot/EFI/GRUB/grubx64.efi`):*

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --modules="tpm" --disable-shim-lock
sbctl sign-all
grub-mkconfig -o /boot/grub/grub.cfg
```

### الخطوة 4: الخروج النظيف وإعادة التشغيل

```bash
exit
sudo umount -R /mnt/arch
sudo reboot
```

---

## 6. مرجع سريع لأوامر التشخيص

| الأمر | الوظيفة |
| :--- | :--- |
| `sudo sbctl status` | عرض حالة Secure Boot و Setup Mode و Vendor Keys |
| `sudo sbctl verify` | فحص توقيع جميع ملفات EFI والكيرنل داخل `/boot` |
| `sudo sbctl list-files` | عرض قائمة الملفات المسجّلة لإعادة التوقيع التلقائي |
| `sudo sbctl sign-all` | إعادة توقيع كافة الملفات المسجّلة يدوياً |
| `efibootmgr -v` | عرض ترتيب ومدخلات الإقلاع في UEFI |
| `nvidia-smi` | التأكد من تحميل تعريف NVIDIA بنجاح تحت Secure Boot |
