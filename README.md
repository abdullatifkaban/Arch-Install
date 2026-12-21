# VirtualBox Üzerine Arch Linux Kurulumu

VirtualBox sanal makine üzerine adım adım Arch Linux kurulumu yapıyoruz. Bu sayfanın hazırlanmasında [Arch Linux Installation Guide (Türkçe)](https://wiki.archlinux.org/title/Installation_guide_(T%C3%BCrk%C3%A7e)) sayfasından faydalanılmıştır.

Son güncelleme: `21.12.2026`

## Ön Hazırlıklar

### ISO Dosyası İndirme

[İndirme](https://archlinux.org/download/) sayfasından son Arch Linux ISO dosyasını indiriniz. Mümkünse indirdiğiniz ISO'nun PGP imzasını da aynı sayfadaki yönergelere göre doğrulayınız.

### VirtualBox Sanal Makine Özellikleri

Aşağıdaki özelliklerde bir sanal makine oluşturup indirilen ISO kalıbını yerleştirip makineyi başlatınız.

* 4 GB RAM
* 4 çekirdek işlemci
* 30 GB disk alanı
* EFI etkinleştirme: Açık

![VirtualBox Settings](img/VirtualboxSettings.png)

> [!NOTE]
> Arch Linux kurulum kalıbı Secure Boot'u desteklemez. Sanal makinede Secure Boot kapalı olmalıdır.

### Klavye ayarları

Varsayılan dil İngilizce olduğu için öncelikle klavye düzenini Türkçe-Q klavye olarak ayarlayalım. Kullanılabilir düzenler `localectl list-keymaps` komutu ile listelenebilir.

```bash
loadkeys trq
```

### Önyükleme modunu doğrulama

Sistemin UEFI modunda önyüklendiğinden emin olalım:

```bash
cat /sys/firmware/efi/fw_platform_size
```

Çıktı `64` (veya `32`) olmalıdır. `No such file or directory` dönerse sistem BIOS/CSM modunda önyüklenmiş demektir; sanal makine ayarlarından EFI'nin etkin olduğunu kontrol edin.

### İnternet bağlantısı

Sanal makine ağ ayarları (varsayılan NAT) ile genellikle bağlantı otomatik gelir. Kontrol etmek için:

```bash
ping -c 3 archlinux.org
```

Gerekirse `ip link` ile ağ arayüzlerini kontrol edebilirsiniz.

### Sistem saati ayarı

Canlı ortamda `systemd-timesyncd` etkindir ve internet bağlantısı kurulduğunda saat otomatik olarak senkronize edilir. Saatin senkronize olduğunu doğrulamak için:

```bash
timedatectl
```

Saat dilimi, kurulan sistemde ayrıca ayarlanacaktır.

### Disk Bölümleme

Sistemin kurulacağı disk bölümünü oluşturmadan önce `lsblk` komutu ile mevcut yapıyı bir görelim.

![Disk Yapısı](img/lsblk-1.png)

`sda` isimli disk bizim sanal makineye verdiğimiz 30GB'lık bölümü temsil ediyor. Burayı bölümleyerek disk yapısını ayarlayalım. Bunun için `cgdisk` aracını kullanalım.

```bash
cgdisk /dev/sda
```

`Press any key to continue...` yazısını `Enter` tuşu ile geçip bölümleme ekranına geçiyoruz. Sırasıyla aşağıdaki özelliklerde 3 adet bölüm oluşturuyoruz:

| Boyut  | Bağlantı Noktası | Bölüm    | Bölüm Tipi                      |
|-------:|------------------|----------|---------------------------------|
| 1 GB   | /efi             | /dev/sda1 | EFI System (ef00)              |
| 4 GB   | [Swap]           | /dev/sda2 | Linux swap (8200)              |
| ~25 GB | /                | /dev/sda3 | Linux x86-64 kök dizini (8304) |

![cgdisk](img/cgdisk_ust.png)
![cgdisk](img/cgdisk_alt.png)

1. **EFI System (ESP):** [ ` New  `]
    - First Sector: (Boş geçiyoruz)
    - Size in sectors: `1G`
    - Hex Code or GUID: `ef00`
    - Enter new partition name: `boot`
2. **Swap:** [ ` New  `]
    - First Sector: (Boş geçiyoruz)
    - Size in sectors: `4G`
    - Hex Code or GUID: `8200`
    - Enter new partition name: `swap`
3. **Root:** [ ` New   `]
    - First Sector: (Boş geçiyoruz)
    - Size in sectors: (Kalan tüm alanı kullanmak için boş geçiyoruz)
    - Hex Code or GUID: `8304`
    - Enter new partition name: `root`
4. [ ` Write  `]
    - Are you sure?: `yes`
5. [ ` Quit  `]

Bu işlemlerin sonunda aşağıdaki görüntü oluşmaktadır:

![Disk Partition](img/disk-partition.png)

### Bölüm Biçimlendirme

`lsblk` komutu ile diskin son durumuna bakıp, yukarıda oluşturduğumuz her bir bölümü teker teker biçimlendirelim.

![Disk son durum](img/lsblk-2.png)

1. **EFI System (ESP)** bölümünü biçimlendirelim:

```bash
mkfs.fat -F 32 /dev/sda1
```

2. **Takas** bölümünü swap olarak ayarlayalım:

```bash
mkswap /dev/sda2
```

3. **Kök** bölümünü biçimlendirelim:

```bash
mkfs.ext4 /dev/sda3
```

### Dosya Sistemlerini Disk Bölümlerine Bağlama

Oluşturduğumuz disk bölümlerine uygun dosya sistemlerini bağlayalım.

> [!WARNING]
> Burada sıralama önemli. Önce kök (/) bölümünü bağlayıp sonra EFI bölümünü bağlamak gerekiyor. Aksi halde EFI için yapılan mount işlemi düzgün çalışmıyor.

> [!NOTE]
> `/boot/efi` yerine güncel öneri olan `/efi` bağlama noktası kullanılmıştır. `/boot` da geçerli bir alternatiftir.

1. **root** bölümünü `/mnt` klasörüne bağlayalım:

```bash
mount /dev/sda3 /mnt
```

2. **EFI** bölümünü yeni bir klasör oluşturup oraya bağlayalım:

```bash
mkdir -p /mnt/efi
mount /dev/sda1 /mnt/efi
```

3. **swap** bölümünü etkinleştirelim:

```bash
swapon /dev/sda2
```

Son durumu yine `lsblk` ile kontrol ediyoruz. Sonuç aşağıdaki gibi olmalıdır:

![Disk son durum](img/lsblk-3.png)

## Kurulum

### Temel Paketleri Yükleme

Temel Linux çekirdeği ve bazı konfigürasyonlar için gereken paketleri kuralım:

```bash
pacstrap -K /mnt base linux linux-firmware nano networkmanager sudo
```

> [!TIP]
> Sanal makinede CPU mikrokod güncellemeleri ve `linux-firmware` çoğunlukla gerekmez; dilerseniz `linux-firmware` paketini atlayabilirsiniz.

### Fstab

Bir fstab dosyası oluşturarak disk yapısını burada saklayalım. UUID'leri veya etiketleri tanımlamak için `-U` veya `-L` bayrakları kullanılır.

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Oluşturulan `/mnt/etc/fstab` dosyasını kontrol etmeyi unutmayın; gerekirse düzenleyin.

### Yeni Sisteme Giriş

`arch-chroot` komutu ile yeni kurulan sistemin köküne geçiş yapalım:

```bash
arch-chroot /mnt
```

### Yeni Sistemin Zaman Ayarı

Zaman dilimini `İstanbul` olarak ayarlayalım:

```bash
ln -sf /usr/share/zoneinfo/Europe/Istanbul /etc/localtime
```

Ayarladığımız zaman dilimine uygun `/etc/adjtime` dosyasını oluşturmak için `hwclock` komutunu çalıştıralım (bu komut donanım saatinin UTC olduğunu varsayar):

```bash
hwclock --systohc
```

Saatte kaymayı önlemek için zaman senkronizasyonunu etkinleştirelim:

```bash
systemctl enable systemd-timesyncd
```

### Yerelleştirme

Temel paketleri kurarken metin editörü olarak kurduğumuz `nano`'yu kullanarak `/etc/locale.gen` dosyasını açıp `tr_TR.UTF-8 UTF-8` yerel bölge ifadesinin başındaki yorum işaretini (# sembolü) silelim.

```bash
nano /etc/locale.gen
```

![Locale.gen](img/locale-gen.png)

Ardından sistem yerelleştirme ayarlarını şu komut ile oluşturalım:

```bash
locale-gen
```

`locale.conf` dosyasını oluşturup `LANG` değişkenini Türkçe dili için tanımlayalım:

```bash
nano /etc/locale.conf
```

`/etc/locale.conf` içeriği:

```
LANG=tr_TR.UTF-8
```

`vconsole.conf` dosyasını düzenleyerek klavye düzenini değiştirelim ve bu düzeni kalıcı hâle getirelim:

```bash
nano /etc/vconsole.conf
```

`/etc/vconsole.conf` içeriği:

```
KEYMAP=trq
```

### Ağ yapılandırması

hostname dosyasını oluşturup bilgisayar adını ayarlayın:

```bash
nano /etc/hostname
```

`/etc/hostname` içeriği (yalnızca küçük harf, rakam ve `-` kullanılabilir):

```
bilgisayar_adiniz
```

### Initramfs

Yeni initramfs oluşturmak genellikle gerekli değildir çünkü pacstrap ile sistem çekirdeği yüklenirken mkinitcpio çalıştırılır ve initramfs oluşturulur. Ancak varsayılan konsol klavye düzenini değiştirdiğimiz (`KEYMAP=trq`) için initramfs'i yeniden oluşturmak önerilir:

```bash
mkinitcpio -P
```

### Kullanıcı Tanımlamaları

İlk önce `passwd` komutu ile kök kullanıcı şifresini ayarlayalım:

```bash
passwd
```

Ardından `useradd` komutu ile yeni bir kullanıcı tanımlıyoruz. Bu kullanıcı için `passwd` komutu ile bir şifre belirliyoruz. Burada kendi adınızı yazabilirsiniz:

```bash
useradd -m ahmet
passwd ahmet
```

`sudo` paketini temel paketlerle birlikte kurmuştuk. Oluşturduğumuz kullanıcıya admin yetkisi vermek için kullanıcıyı `wheel` grubuna ekleyip `visudo` ile ilgili satırı etkinleştirelim:

```bash
usermod -aG wheel ahmet
EDITOR=nano visudo
```

`visudo` içinde `# %wheel ALL=(ALL:ALL) ALL` satırını bulup başındaki `#` işaretini kaldırıp dosyayı kaydediyoruz.

### Yeni Sistemi İnternete Bağlama

Daha önce kurduğumuz `networkmanager` paketini kullanarak ağ ayarlamalarını yapalım:

```bash
systemctl enable NetworkManager
```

### Önyükleyici Kurulumu

> [!WARNING]
> Öncelikle `lsblk` ile disk bölümlerinin doğru bağlandığından emin olalım. Eğer sda1 bağlı değil ise [Dosya Sistemlerini Disk Bölümlerine Bağlama](#dosya-sistemlerini-disk-bölümlerine-bağlama) adımına geri dönüp o aşamada işlemlerin doğru yapıldığından emin olmak gerekiyor.

UEFI sistemler için `Grub` kurulumu ve tanımlamalarını yapalım:

```bash
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

### Çıkış ve Yeniden Başlatma

Kurulumu tamamladık. Sistemden çıkış yapıp bağlı diskleri ayıralım. Sonrasında sistemi yeniden başlatıp yeni kurulu Arch Linux sistemimize giriş yapalım.

> [!IMPORTANT]
> Yeniden başlatmadan hemen önce bağlı ISO dosyasını ayırmayı unutmayalım.

```bash
exit
umount -R /mnt
reboot
```

## KDE Plasma Kurulumu

Masaüstü ortamlarından biri olan KDE Plasma kurulumu için aşağıdaki komutu çalıştıralım:

```bash
sudo pacman -S plasma sddm
```

Birkaç ek paket daha kuralım. Sonra işimize yarayabilir:

```bash
sudo pacman -S konsole kate
```

Ses için PipeWire paketlerini de kurabiliriz:

```bash
sudo pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber
```

Son olarak açılışta grafik arayüzün gelebilmesi için `sddm` servisini etkinleştirip başlatalım:

```bash
sudo systemctl enable --now sddm
```

Sadece sonraki açılışta başlamasını istiyorsanız `sudo systemctl enable sddm`, hemen başlatmak istiyorsanız `sudo systemctl start sddm` kullanabilirsiniz.

Kullanıcı şifremizi girdikten sonra sistemimiz hazır!

![Arch Linux](img/final.png)
