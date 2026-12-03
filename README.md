<div align="center">

<img src="assets/logo.svg" width="96" height="96" alt="PeerDesk logosu" />

# PeerDesk

**Sunucusuz, uçtan uca şifreli, ücretsiz uzak masaüstü.**

Karşı tarafın ID'sini yaz, o onaylasın, bağlan. Hesap yok, abonelik yok, arada şirket sunucusu yok.

<a href="https://github.com/shadow-lo/PeerDesk-releases/releases/latest"><img src="https://img.shields.io/badge/İndir-Windows%2010%2F11-2563eb?style=for-the-badge&logo=windows&logoColor=white" alt="Windows için indir" /></a>

<sub>Tek dosya, ~6 MB · 64 bit · <a href="https://github.com/shadow-lo/PeerDesk-releases/releases">Tüm sürümler</a> · <a href="https://github.com/shadow-lo/PeerDesk">Kaynak kodu</a></sub>

<br /><br />

<img src="assets/home.png" alt="PeerDesk ana ekranı" width="820" />

</div>

---

## Üç adımda bağlan

1. **İki bilgisayara da kur.** Yukarıdaki düğmeye bas, açılan sayfadan `PeerDesk-setup.exe` dosyasını indir ve çalıştır. Kurulum kendi kendine biter.
2. **ID'ni paylaş.** Ana ekrandaki ID'yi kopyala ve bağlanacak kişiye gönder.
3. **Onayla.** Karşı taraf ID'ni yazıp bağlan dediğinde ekranına istek gelir. Neye izin vereceğini seç, kabul et.

## Neler yapabilir?

| | |
|---|---|
| **Uzaktan kontrol** | Fare ve klavye. Türkçe klavye, AltGr ve farklı ekran ölçekleri doğru çalışır. |
| **Akıcı görüntü** | Donanım hızlandırmalı H.264, ağa göre kendini ayarlar. Çoklu monitör, tam ekran. |
| **Ses** | Karşı bilgisayarın sesi, kayıplara dayanıklı. |
| **Dosya gönderme** | Pencereye sürükle bırak. Büyük dosyalar, kopunca kaldığı yerden devam. |
| **Pano** | Kopyalanan metin iki yönde eşitlenir (izin verilirse). |
| **Otomatik güncelleme** | Açılışta yeni sürümü bulur, tek tıkla kurar. |

<table>
  <tr>
    <td width="50%"><img src="assets/request.png" alt="Bağlantı isteği" /></td>
    <td width="50%"><img src="assets/viewer.png" alt="Uzak ekranı izleme" /></td>
  </tr>
  <tr>
    <td><b>Bağlantı isteği.</b> Fare/klavye, dosya, pano ve sese sen karar verirsin.</td>
    <td><b>İzleme.</b> Kalite göstergesi, ekran seçimi, dosyalar, tam ekran.</td>
  </tr>
</table>

<sub>İzleme görselindeki masaüstü temsilidir.</sub>

## Güvende misin?

- **Onaysız kimse bağlanamaz.** Her bağlantı ekranında onay ister. İstersen parola da koyabilirsin.
- **Yönetim sende.** Bağlantı sırasında izinleri istediğin an kapatırsın. Karşı taraf PeerDesk penceresini göremez, ona tıklayamaz.
- **IP adresin görünmez.** Uygulama sadece ID gösterir. Gizli modda onaydan sonra da IP'n gizli kalır.
- **Uçtan uca şifreli.** Bağlantı mümkünse doğrudan iki bilgisayar arasında kurulur, değilse şifreli röle üzerinden geçer; röle içeriği göremez.
- **Açık kaynak.** Kodun tamamı [PeerDesk](https://github.com/shadow-lo/PeerDesk) reposunda. Güncellemeler imzalıdır, imzası tutmayan dosya kurulmaz.

<p align="center"><img src="assets/hosting.png" alt="Paylaşırken izin ekranı" width="560" /></p>

## Sık sorulanlar

**Windows "bilinmeyen yayımcı" uyarısı veriyor.**
Kurulum dosyası henüz ticari bir sertifikayla imzalanmadı. "Ek bilgi" ve ardından "Yine de çalıştır" ile devam edebilirsin.

**İki tarafta farklı sürüm olursa?**
Protokol değiştiyse bağlantı kurulmaz. İki tarafın da en son sürümde olması yeterli; uygulama açılışta güncellemeyi kendisi önerir.

**Yönetici olarak açılmış pencerelere tıklanmıyor.**
Windows buna izin vermez. Uzaktaki kişinin o pencereyi kendisi açması gerekir; servis modu ileride gelecek.

**Ücretli mi?**
Hayır. Ücretsiz ve açık kaynak (AGPL-3.0).

## Lisans

[AGPL-3.0-or-later](https://github.com/shadow-lo/PeerDesk/blob/main/LICENSE)
