# NeseB — Aile & Kuşak Ağacı

**Çevrimdışı çalışan, hesap gerektirmeyen, verileri yalnızca sizin cihazınızda duran modern soy ağacı uygulaması.**

NeseB, aile büyüklerinizin ve akrabalarınızın kayıtlarını tutmanız, kuşaklar arasındaki bağları görmeniz ve bunu aile üyeleriyle paylaşmanız için hazırlanmış tek sayfalık bir web uygulamasıdır (PWA). Telefona uygulama gibi kurulabilir, internet olmadan çalışır.

| Masaüstü | Mobil |
|---|---|
| ![Masaüstü pano](docs/pano.png) | ![Mobil pano](docs/mobil.png) |

> Ekran görüntülerindeki kişiler örnek (kurgusal) aile verisidir.

**Canlı sürüm:** `https://<kullanici-adiniz>.github.io/<depo-adi>/` *(GitHub Pages adresinizi buraya yazın)*

---

## Neden NeseB?

Klasik soy ağaçları tüm kayıtları tek bir devasa panoda gösterir. Büyük bir ailede bu, kişinin kendisini ilgilendirmeyen yüzlerce kartın arasında kaybolması demektir. NeseB bunun yerine **kişi odaklı, dinamik bir pano** sunar: bir karta dokunduğunuzda o kişi merkeze gelir ve yalnızca onunla ilgili akrabalar görünür.

## Özellikler

### Dinamik pano
- **Odak mantığı:** Bir karta dokunun, pano o kişiye kaysın. Üstte ataları, altta torunları görünür.
- **Kapsam seçimi:**
  - **Soy:** yalnızca üst ve alt soy
  - **+ Kardeş** (varsayılan): soy + kardeşler ve eşleri
  - **Geniş Aile:** amca, hala, dayı, teyze, kuzen ve yeğenler de dahil
- **Geri** düğmesiyle önceki kişiye dönüş, **Tüm Ağaç** düğmesiyle tüm kayıtları görme.
- Kartlarda odaktaki kişiye göre ilişki etiketi: Eş, Ebeveyn, Kardeş, Amca/Hala/Dayı/Teyze, Kuzen, Yeğen, Torun…
- Aynı kişinin birden fazla evliliği desteklenir (ör. Ziya | Fatma | Yunus düzeni).
- **Renkli bağ çizgileri:** Her evlilik ve o evliliğin çocukları kendi rengini taşır; çizgi, kalpten çıkar. Hangi çocuğun hangi evlilikten olduğu açıkça görülür.
- Kardeşler doğum yılına göre soldan sağa dizilir.
- Parmakla yakınlaştırma, sürükleyerek gezinme, "Sığdır ve Ortala".

### Kayıtlar
- Ad, memleket/doğum yeri, doğum ve vefat tarihi, not, fotoğraf (dosyadan veya kameradan).
- Esnek tarih biçimleri: `GG.AA.YYYY`, `AA.YYYY`, `YYYY`, yaklaşık tarih için `~YYYY` (ayrıca `2000-02-15` ve `12 Nisan 1948` yazımları da tanınır). Geçersiz tarihler (ör. 31.02) reddedilir.
- "Vefat etti (tarihi bilinmiyor)" işareti.
- Türkçe karakterden bağımsız arama (`huseyin` yazınca Hüseyin bulunur).
- Mantıksız bağlantılar engellenir (kişi kendi torununu ebeveyn yapamaz, ikiden fazla ebeveyn eklenemez).

### Yedekleme, paylaşım ve dışa aktarım
- **JSON yedek** al / yükle. İçe aktarma, örnek aile yükleme ve silme işlemlerinden önce otomatik yedek alınır; **Son Yedeği Geri Yükle** ile geri dönülebilir.
- **GEDCOM 5.5.1** (`.ged`) içe/dışa aktarma (standart tarih biçimi, çok satırlı not, Türkçe karakterli eski dosyalar).
- **"Bu kişinin ailesini paylaş":** Yalnızca seçili kişinin ailesini içeren ayrı bir JSON dosyası üretir; akrabalarınıza tüm kayıtlarınızı göndermeden kendi ağaçlarını verebilirsiniz.
- **SVG / PNG** görsel indirme (ekrandaki düzenin aynısı), poster/sayfa yazdırma, kuşak rehberi raporu.
- **Kayıt sağlık kontrolü:** eksik bilgi, geçersiz tarih, ebeveyn–çocuk yaş tutarsızlıkları, soy döngüsü, mükerrer kayıt ve bağlantısız gruplar.

### Uygulama deneyimi
- **PWA:** Ana ekrana eklenir, tam ekran açılır, çevrimdışı çalışır. Karşılama penceresinde ve Ayarlar'da "Uygulamayı Kur" düğmesi bulunur (Android için kurulum penceresi, iPhone için Safari yönergesi).
- Açık / koyu tema, **Türkçe / İngilizce** arayüz.
- Veriler tarayıcının yerel depolamasında tutulur; hesap, sunucu veya izleme yoktur.

---

## Kurulum (GitHub Pages)

1. Bu depoya aşağıdaki dosyaları yükleyin (hepsi aynı klasörde olmalı):

   ```
   index.html
   manifest.json
   sw.js
   icon-192.png
   icon-512.png
   icon-maskable-512.png
   apple-touch-icon.png
   ```

2. **Settings → Pages** bölümünden kaynağı ana dalın kök klasörü olarak seçin.
3. Birkaç dakika sonra `https://<kullanici-adiniz>.github.io/<depo-adi>/` adresinde uygulama yayında olur.

> PNG ikonlar eksik olursa Android'de "Uygulamayı yükle" seçeneği çıkmayabilir.

### Güncelleme yaparken
`sw.js` içindeki `CACHE_NAME` sürümünü (`neseb-pwa-vX.Y.Z`) her yayında artırın. Sayfa açılışı önce ağdan yüklendiği için kullanıcılar yeni sürümü sayfayı yenileyince görür.

### Yerelde deneme
Servis çalışanı `file://` ile çalışmaz; basit bir yerel sunucu kullanın:

```bash
python3 -m http.server 8000
# sonra http://localhost:8000 adresini açın
```

---

## Veri ve gizlilik

- Tüm kayıtlar **yalnızca kullandığınız cihazın tarayıcısında** saklanır.
- Uygulama kayıtlarınızı bir sunucuya göndermez.
- Başka bir cihaza taşımak için JSON yedeği veya "ailesini paylaş" dosyasını kullanın.
- Tarayıcı verilerini temizlerseniz kayıtlar silinir; düzenli **JSON yedek** almanız önerilir.

## Bilinen sınırlamalar

- Cihazlar arası otomatik eşitleme yoktur; aktarım dosya ile yapılır.
- Fotoğraflar tarayıcı depolamasında (yaklaşık 5 MB sınırı) saklandığından çok sayıda fotoğraf depolamayı doldurabilir; dolduğunda uygulama uyarı verir.
- Bir kişiye en fazla iki ebeveyn bağlanabilir.
- 150'den fazla kişilik ağacın tamamı tek ekrana sığdırıldığında kartlar küçülür; bu tür ağaçlarda kişi odaklı görünüm önerilir.

## Dosya yapısı

| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın tamamı (arayüz, stil, kod) |
| `manifest.json` | PWA tanımı ve ikonlar |
| `sw.js` | Çevrimdışı çalışma ve güncelleme (servis çalışanı) |
| `icon-*.png`, `apple-touch-icon.png` | Uygulama simgeleri |
| `docs/` | README görselleri |

## Geri bildirim

Öneri ve hata bildirimleri için depoda bir **Issue** açabilir veya uygulamanın Ayarlar bölümündeki "Dilek / Öneri" alanını kullanabilirsiniz.

## Lisans

*Lisans bilgisi buraya eklenecek.*
