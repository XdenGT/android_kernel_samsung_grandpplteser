# Kernel — grandpplteser (SM-G532F), LineageOS 16.0

`grandpplteser` için staging kernel ağacı. Kaynak:
`/home/aden/android/los16_refs/kernel_grandppltedx` (`main`, `b96f71fe`,
Linux 3.18.53). Git geçmişi taşınmadı; yeni repo olarak GitHub `XdenGT`
hesabına push edilmek üzere hazırlanmıştır.

> Durum: **Derleme denenmedi.** Bu turda yalnızca dosya/config düzeyinde Pie
> portları uygulandı; kernel build'i sonraki oturumda yapılacak.

## Taban ve hedef
- Taban: grandppltedx 3.18.53 (Samsung G532G Oreo kernel).
- Hedef: SM-G532F / `grandpplteser`, tek SIM, 32-bit (`arch/arm`).
- Defconfig: `arch/arm/configs/grandpplteser_defconfig`
  (`mt6737t-grandpplte_defconfig` → yeniden adlandırıldı).
  `build_kernel.sh` ve `README_Kernel.txt` içindeki defconfig adı güncellendi.
- `build_kernel.sh` hâlâ eski göreli toolchain yolunu kullanıyor; toolchain ve
  build ortamı sonraki oturumda ele alınacak.

## Değişen dosyalar / yapılan portlar

### Binder — `BINDER_SET_CONTEXT_MGR_EXT`
- `drivers/staging/android/uapi/binder.h`: eklendi:
  `#define BINDER_SET_CONTEXT_MGR_EXT _IOW('b', 13, struct flat_binder_object)`
- `drivers/staging/android/binder.c`:
  - `binder_ioctl_set_ctx_mgr()` artık opsiyonel
    `struct flat_binder_object *fbo` alıyor.
  - `BINDER_SET_CONTEXT_MGR_EXT` ioctl case'i eklendi
    (`copy_from_user` + `binder_ioctl_set_ctx_mgr(filp, &fbo)`).
  - Mevcut `BINDER_SET_CONTEXT_MGR` çağrısı `NULL` ile çağırıyor.
  - `binder_new_node(proc, fbo)` verilen flat object'i kullanıyor.
- Kaynak: `alps-mp-p0.mp2` (`android-3.18`); Nokia `pie_00WW_5_230`
  aynı değişikliğe sahip. Değişiklik öncesinde bu ioctl yoktu.

### SELinux `map` izni — **ertelendi, boot blocker değil**
- grandppltedx, alps-mp-p0.mp2 ve Nokia heart ağaçlarında
  `security/selinux/include/classmap.h` ve `hooks.c` içinde `map` /
  `FILE__MAP` izni **yok**; 4.14+ backport kaynağı bu üç ağaçta bulunamadı.
- 3.18 kernel tanımadığı `map` iznini yok sayarak Pie politikasını yükler;
  bu nedenle **boot blocker değildir**. Enforcing aşamasında `classmap.h` +
  `hooks.c` ile eklenecek (şimdilik ertelendi).
- SELinux v30/xperms kodu zaten mevcut. `security/selinux/*.orig` ve
  `*.rej` patch artıkları hâlâ ağaçta; build öncesi temizlenip xperms
  patch'inin derlendiği doğrulanmalı.

### Quota / sdcardfs
- `arch/arm/configs/grandpplteser_defconfig`:
  - `CONFIG_QUOTA=y`
  - `CONFIG_QUOTACTL=y`
  - `CONFIG_QFMT_V2=y`
  - `CONFIG_EXT4_FS_SECURITY=y`
- `fs/quota` kaynakları ve Kconfig girişleri zaten mevcut.
- `CONFIG_SDCARD_FS=y` korundu.
- Cihaz tarafında `ro.sys.sdcardfs=0` kaldırıldı; staging'de
  `ro.sys.sdcardfs=true` olarak ayarlandı (device staging).

### uid_sys_stats
- `drivers/misc/uid_sys_stats.c` alps/Nokia'daki tam sürümle değiştirildi
  (712 satır; iki referansta aynı). `/proc/uid_cputime` ve `/proc/uid_io`
  istatistiklerini sağlıyor.
- `drivers/misc/Kconfig`: `UID_SYS_STATS` artık `bool`, bağımlılığı
  `PROFILING && TASK_XACCT && TASK_IO_ACCOUNTING`; `UID_SYS_STATS_DEBUG`
  eklendi.
- `drivers/misc/Makefile`: `obj-$(CONFIG_UID_CPUTIME)` →
  `obj-$(CONFIG_UID_SYS_STATS)`.
- Defconfig: `CONFIG_UID_CPUTIME=y` → `CONFIG_UID_SYS_STATS=y`;
  `CONFIG_TASK_XACCT=y` ve `CONFIG_TASK_IO_ACCOUNTING=y` eklendi.
- `CONFIG_UID_CPUTIME` hedef defconfig'te artık yok.

### P0-B Wi-Fi suspend — zaten mevcut, dokunulmadı
- `gen2` `gl_wext_priv.c`: `CMD_SETSUSPENDMODE` +
  `priv_driver_set_suspend_mode_android8()`.
- `gen3` `gl_wext_priv.c`: `CMD_SETSUSPENDMODE` +
  `priv_driver_set_suspend_mode()` / `wlanSetSuspendMode()`.
- Kod değişikliği yapılmadı; Pie build'inde regresyon testi yapılmalı.

### P2-BT log rate-limit
- `drivers/misc/mediatek/connectivity/common/conn_soc/linux/pub/stp_chrdev_bt.c`:
  `BT_read()` içindeki EAGAIN "Non-blocking read, no data is available!"
  logu `BT_ERR_FUNC` → `BT_DBG_FUNC` yapıldı.

### Diğer
- `CONFIG_SECURITY_SELINUX_DEVELOP=y` açık (doğrulandı).
- `CONFIG_SECURITY_SELINUX_ALWAYS_PERMISSIVE=y` korundu (ilk boot
  permissive). Kaldırılması enforcing işine bırakıldı.
- `CONFIG_MTK_RAM_CONSOLE=y` ve DRAM ram console ayarları açık; bootloop
  debug'da `/proc/last_kmsg` kullanılabilir. pstore varsa
  `/sys/fs/pstore/console-ramoops-0`.
- Referans ağaçtaki `InSuspendMode' ` adlı 17 KB'lık man-page artığı
  staging'den silindi.
- Binary/build çıktısı üretilmedi; build denenmedi.

### Araştırma revizyonu (Oturum 3)
- SELinux `map` izni ertelendi; boot blocker değil (yukarıda).
- Defconfig'te doğrulandı: `CONFIG_QUOTA`, `CONFIG_QFMT_V2`,
  `CONFIG_QUOTACTL`, `CONFIG_EXT4_FS_SECURITY`, `CONFIG_UID_SYS_STATS`,
  `CONFIG_TASK_XACCT`, `CONFIG_TASK_IO_ACCOUNTING`,
  `CONFIG_SECURITY_SELINUX_DEVELOP`, `CONFIG_MTK_RAM_CONSOLE`.
- Bootloop debug: `/proc/last_kmsg` (MTK ram console), pstore varsa
  `/sys/fs/pstore/console-ramoops-0`; panic sonrası pili çıkarma ve
  TWRP'den `adb pull` notu.

## Eksik Pie yamaları / açık işler
1. SELinux `map` izni backport'u (4.14+) — ertelendi; boot blocker değil.
2. SELinux patch artıkları (`*.orig`, `*.rej`) temizliği ve xperms build
   doğrulaması.
3. Binder secctx özellikleri (`FLAT_BINDER_FLAG_TXN_SECURITY_CTX`,
   `struct binder_transaction_data_secctx`, `BR_TRANSACTION_SEC_CTX`)
   alps/Nokia'da var; bu turda portlanmadı. Bu tur için yalnızca
   `BINDER_SET_CONTEXT_MGR_EXT` gerekliydi; Pie için ayrıca
   değerlendirilmeli.
4. `binderfs` yok; Pie için zorunlu değil.
5. sdcardfs'in 3.18.119 sürümündeki 5 dosya (`dentry.c`, `inode.c`,
   `main.c`, `sdcardfs.h`, `super.c`) portlanmadı; adoptable storage
   sorunlarında değerlendirilmeli.
6. alps/Nokia'daki daha yeni `xt_qtaguid.c` ve `seccomp.c` portlanmadı.
7. `CONFIG_UID_SYS_STATS_DEBUG` etkin değil (varsayılan n).
8. **Derleme testi yapılmadı:** binder değişikliğinin derlendiği
   doğrulanmalı. SELinux `map` izni ertelendi; boot blocker değil.

## Kaynaklar
- Referans kernel: `/home/aden/android/los16_refs/kernel_grandppltedx`
  (`main`, `b96f71fe`, 3.18.53).
- Uyumluluk referansları:
  `/home/aden/android/los16_refs/alps-mp-p0.mp2_kernels` (`android-3.18`)
  ve `/home/aden/android/los16_refs/kernel_nokia_heart` (`pie_00WW_5_230`).
- Plan/notlar: `E:\LOS16\LOS16-plan.md`, `E:\LOS16\02-REFS\refs-notes.md`.
