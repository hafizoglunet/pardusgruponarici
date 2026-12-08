# 🛡️ Hafızoğlu.NeT — MEB Pardus ETAP Otomatik GRUB Onarım ve Koruma Aracı

<p align="center">
  <img src="./banner.jpg" alt="Hafizoglu.NeT Pardus ETAP GRUB Onarici Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/hafizoglunet/pardusgruponarici/releases/latest/download/Hafizoglu_ETAP_Grub_Onarici.iso">
    <img src="https://img.shields.io/badge/%C4%B0ND%C4%B0R-ISO%20%C4%B0maj%C4%B1%20(195%20MB)-16a34a?style=for-the-badge&logo=linux&logoColor=white" alt="ISO İndir">
  </a>
  <a href="https://github.com/hafizoglunet/pardusgruponarici/releases/latest/download/hafizoglu-etap-cokme-onleyici_1.0.0_all.deb">
    <img src="https://img.shields.io/badge/%C4%B0ND%C4%B0R-.DEB%20Paketi%20(4%20KB)-2563eb?style=for-the-badge&logo=debian&logoColor=white" alt="DEB İndir">
  </a>
  <a href="https://github.com/hafizoglunet/pardusgruponarici/releases/latest">
    <img src="https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.0.0-0284c7?style=for-the-badge" alt="Sürüm v1.0.0">
  </a>
  <a href="https://www.hafizoglu.net/pardus-etap-tek-tikla-grub-onarici-ve-cokme-onleyici-iso/">
    <img src="https://img.shields.io/badge/Destek%20ve%20Yorumlar-Hafizoglu.NeT-d97706?style=for-the-badge" alt="Destek ve Yorumlar">
  </a>
</p>

---

## 📌 Hangi Sorunu Çözer?

MEB **Faz 2** (ve UEFI tabanlı Faz 1 Yükseltilmiş / Faz 3) **Pardus ETAP** etkileşimli tahtalarda anakart BIOS (`CR2032`) pili bittiğinde, elektrik kesintisi veya şalter kapatmaları sonrasında UEFI NVRAM önyükleme kayıtları silinmekte ve tahtalar açılışta siyah **`grub>`** (veya `initramfs` / `Emergency Mode`) ekranında takılı kalmaktadır.

**Hafızoğlu ETAP GRUB Onarıcı**, etkileşimli tahtaya **klavye dahi takmaya gerek kalmadan** (dokunmatik ekran, USB fare, klavye veya 10 saniyelik tam otomatik sayaç ile) saniyeler içinde önyükleyiciyi onarır ve kalıcı koruma kalkanı kurar.

---

## ✨ Öne Çıkan Özellikler

- 🖥️ **1080p / 4K Büyük Ekran Uyumu (`16x32` HiDPI Arayüz):** Sınıfın en arkasından bile net okunabilen büyük, renkli Türkçe/ASCII kontrol ekranı.
- 👆 **Klavyesiz Dokunmatik + Fare + Otomatik Sayaç Desteği:**
  - Faz 2 kızılötesi (IR) ve kapasitif dokunmatik ekranlarla doğrudan uyumludur; ekrandaki kutulara parmağınızla dokunmanız yeterlidir.
  - Dokunmatiği arızalı ve klavyesi olmayan tahtalarda **10 saniye** beklendiğinde varsayılan onarım otomatik başlar.
- 🛡️ **Kalıcı Çökme Önleyici Kalkan (Seçenek 2 & Gömülü `.deb` Paketi):**
  - **BIOS Pili Bitmesi Koruması:** UEFI evrensel yedek yolunu (`/EFI/BOOT/BOOTX64.EFI`, Secure Boot uyumlu `shimx64.efi` + `grubx64.efi` + `grub.cfg`) kurar ve sonsuz reset döngüsüne yol açan `fbx64.efi` kalıntısını temizler. BIOS pili bitik kalsa dahi her elektrik kesintisinde tahta sorunsuz açılır.
  - **Şalterden Kapatma (`initramfs`) Koruması:** `fsck.mode=auto fsck.repair=yes` yapılandırmasıyla ani elektrik kesintilerinde manuel `fsck` ekranında takılmayı önler.
  - **`Emergency Mode` Koruması:** `/etc/fstab` içerisindeki `/boot/efi` bağlantısına `nofail` güvencesi ekler.
  - **Kendi Kendini Onaran Servis:** Açılışta ve `apt` güncellemeleri sonrasında `BOOTX64.EFI` yedeğini denetleyip silinmişse otomatik yeniler.
- 🔒 **%100 Canlı USB Güvenliği:** Kendi çalıştığı USB belleği (Ventoy / Rufus) otomatik tespit ederek koruma listesine alır; USB belleğin EFI bölümüne kesinlikle dokunmaz.
- 💾 **NVMe, SATA SSD ve eMMC Desteği:** Bölüm sırasına (`sda1`/`sda2`/`nvme0n1p*`/`mmcblk0p*`) ezbere güvenmez; içerik analiziyle doğru Pardus/Debian bölümlerini otomatik eşleştirir.

---

## 🖼️ Tahta Karşılama Ekranı (3 Seçenekli TUI)

<p align="center">
  <img src="./tui_ekran_onizleme.png" alt="3 Secenekli Etkilesimli Tahta Onarim Ekrani" width="92%">
</p>

| Seçenek | İşlevi |
| :--- | :--- |
| **`[ 1 ] SADECE GRUB ONARIMI YAP (Hızlı Kurtarma)`** | *(Varsayılan - 10 sn otomatik sayaç)* Çift katmanlı UEFI Fallback (`/EFI/BOOT/BOOTX64.EFI`) + `chroot grub-install --target=x86_64-efi --removable --no-nvram` ve dosya sistemi (`fsck`) onarımını yapar, 2 bip sesi verip tahtayı kapatır. |
| **`[ 2 ] GRUB ONARIMI + KALICI ÇÖKME ÖNLEYİCİ KUR`** | Seçenek 1'deki tüm onarıma ek olarak kurulu Pardus içerisine şalter kapatma (`fsck`), `Emergency Mode` (`nofail`), `APT` güncelleme kancası ve `systemd` kendi kendini onarma kalkanını kalıcı olarak işler. |
| **`[ 3 ] İPTAL ET VE TAHTAYI KAPAT`** | Disk üzerinde hiçbir işlem yapmadan etkileşimli tahtayı güvenli şekilde kapatır. |

---

## 📥 İndirme ve Doğrulama Bilgileri

- 👉 **[Doğrudan İndir (USB Kurtarma): `Hafizoglu_ETAP_Grub_Onarici.iso` (195 MB)](https://github.com/hafizoglunet/pardusgruponarici/releases/latest/download/Hafizoglu_ETAP_Grub_Onarici.iso)**
- 👉 **[Doğrudan İndir (Açık Tahtalar İçin): `hafizoglu-etap-cokme-onleyici_1.0.0_all.deb` (4 KB)](https://github.com/hafizoglunet/pardusgruponarici/releases/latest/download/hafizoglu-etap-cokme-onleyici_1.0.0_all.deb)**

| Özellik | Değer |
| :--- | :--- |
| **ISO Dosya Adı** | `Hafizoglu_ETAP_Grub_Onarici.iso` (`195.00 MB` / `204,472,320` bayt) |
| **ISO MD5 Özeti** | `181edbd45eee63f1fd9befcbe05ce2c2` |
| **ISO SHA-1 Özeti** | `e268272e92d21cc0f22b2559f13b11ddfa3443a5` |
| **ISO SHA-256 Özeti** | `d4e9cd3f70e85f5ce76f56d85279a8b7dd25da926b4723e4bed9f78322d10a62` |
| **DEB Paketi** | `hafizoglu-etap-cokme-onleyici_1.0.0_all.deb` (`4,150` bayt — SHA-256: `8fd38e4aa927760efb6c7771a8e6ab2e7e42b74564f2191857e540baab24d873`) |
| **Önyükleme Desteği** | UEFI (`x86_64` / Secure Boot Uyumlu) & Legacy BIOS (ISOHybrid MBR + GPT) |

---

## 🚀 Kurulum ve Kullanım Rehberi

### 1️⃣ USB Belleğe Hazırlama

#### Yöntem A — Ventoy ile Kullanım *(Önerilen)*
1. **Ventoy** kurulu USB belleğinizin içerisine `Hafizoglu_ETAP_Grub_Onarici.iso` dosyasını doğrudan kopyalayıp yapıştırın.
2. Ekstra yazdırma işlemine gerek yoktur; diğer imajlarınızla yan yana kullanabilirsiniz.

#### Yöntem B — Rufus ile Kullanım
1. **Rufus** programını açın ve `Hafizoglu_ETAP_Grub_Onarici.iso` dosyasını seçin.
2. **Başlat** butonuna basın; Rufus mod sorarsa hem **"ISO Yansı Modu"** hem de **"DD Yansı Modu"** %100 UEFI ve BIOS uyumludur.

---

### 2️⃣ Açılmayan (`grub>` Ekranında Kalan) Tahtada Uygulama
1. Hazırladığınız USB belleği kapalı durumdaki etkileşimli tahtaya takın.
2. Tahtayı güç düğmesinden açın ve Boot Menüsünden USB belleğinizi (`UEFI: ...`) seçin *(Faz 2 Vestel/MSI OPS tahtalarda Boot Menüsü tuşu genellikle **`F7`** tuşudur; BIOS'ta USB 1. sıradaysa tuşa basmaya gerek kalmadan doğrudan açılır)*.
3. Karşılama ekranında dokunmatik ekranla **`[ 1 ]`** veya **`[ 2 ]`** kutusuna dokunun *(dokunmazsanız 10 saniye içinde Seçenek 1 otomatik başlar)*.
4. Canlı ilerleme çubuğu **`%100`** olduğunda ekranda yeşil **`[BASARILI] GRUB ONARIMI TAMAMLANDI!`** mesajı görünür ve **2 kısa bip sesi** duyulur.
5. **USB belleği çıkarın.** Tahta 5 saniye içinde otomatik kapanacaktır; tekrar açtığınızda Pardus ETAP doğrudan başlayacaktır.

---

### 3️⃣ Açık ve Sağlam Pardus Tahtalara Masaüstünden Koruma Kurulumu (`.deb`)
Henüz çökmemiş, aktif çalışan Pardus ETAP 23 / ETAP 19 tahtaları önceden koruma altına almak için USB'den boot etmenize gerek yoktur:

1. 👉 **[`hafizoglu-etap-cokme-onleyici_1.0.0_all.deb` (4 KB) paketini doğrudan indirin](https://github.com/hafizoglunet/pardusgruponarici/releases/latest/download/hafizoglu-etap-cokme-onleyici_1.0.0_all.deb)** *(ayrıca ISO içindeki `/PARDUS_DEB/` klasöründe de bulunur)*.
2. İndirdiğiniz `.deb` dosyasına çift tıklayıp **Pardus Paket Kurucu** ile kurun veya uçbirimde şu komutu çalıştırın:
   ```bash
   sudo dpkg -i hafizoglu-etap-cokme-onleyici_1.0.0_all.deb
   ```

---

## 💬 Destek, Soru ve Yorumlar

Kurulum, kullanım deneyimleriniz, soru, görüş ve destek talepleriniz için resmi konu ve yorum sayfasını ziyaret edebilirsiniz:

- 💬 **Destek ve Yorum Adresi:** [https://www.hafizoglu.net/pardus-etap-tek-tikla-grub-onarici-ve-cokme-onleyici-iso/](https://www.hafizoglu.net/pardus-etap-tek-tikla-grub-onarici-ve-cokme-onleyici-iso/)
- 🌐 **Geliştirici & Diğer Araçlar:** Mahmut Hafızoğlu — [www.hafizoglu.net](https://www.hafizoglu.net)
