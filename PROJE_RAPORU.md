# BrickMaster Studio & Store — Proje Raporu

## Amaç
Bu çalışma, LEGO koleksiyon setleri ve özel MOC tasarımları için ürün tanıtımı, duyuru, rehber ve iletişim içeriklerini tek bir responsive web arayüzünde sunar. Proje, TBL303 Web Tasarımı dersi için istemci taraflı içerik yönetimi yaklaşımını örnekler.

## Sektör Araştırması
Proje alanı çevrimiçi koleksiyon seti ve model tanıtımıdır. Kullanıcıların ürün görseli, set numarası, parça sayısı, yaş seviyesi, açıklama, fiyat ve yapım kılavuzuna hızlı ulaşması; kampanya ve duyuru ayrıntılarını inceleyebilmesi hedeflenmiştir. Ürün bilgileri ve fiyatların teslim öncesi güncel kaynakla doğrulanması gerekir.

## Şablon Seçimi ve Özelleştirmeler
- Şablon: StartBootstrap SB Admin 2.
- URL: https://startbootstrap.com/theme/sb-admin-2
- Bootstrap tabanlı responsive yerleşim, sidebar, kartlar, tablolar, formlar ve Chart.js bileşenleri kullanılmıştır.
- Marka için koyu sidebar ve mavi, sarı, kırmızı, yeşil ürün tema renkleri düzenlenmiştir.

## Sayfa ve Özellikler
- `index.html`: dört ürünlü otomatik slider, duyuru kartları ve modal pencereler.
- Ürün sayfaları: Ferrari Daytona SP3, MOC Orta Çağ Kalesi, UCS Millennium Falcon ve Botanicals Çiçek Duvarı; ürün görselleri, özellikler ve fiyat sunumu.
- `about.html`, `mission.html`, `contact.html`: kurumsal, misyon-vizyon ve iletişim içerikleri; iletişim sayfasında harita ve form arayüzü.
- `guides.html`, `logistics.html`, `missing-part.html`: rehber, lojistik ve eksik parça sayfaları.
- `announcements.html`, `charts.html`, `admin.html`: duyuru arşivi, grafikler ve yönetim paneli arayüzü.

## Karşılaşılan Sorunlar ve Çözümler
Dosya yolları, sidebar ürün bağlantıları, ürün renk temaları ve görsel galerileri düzenlenmiştir. İndirme akışları `docs/` klasöründeki örnek demo dosyalarına yönlendirilmiştir. Bu örnekler resmi kılavuz veya gerçek kampanya belgesi değildir.

## İstemci Tarafı Demo Sınırları
Site statik HTML/CSS/JavaScript tabanlıdır. Sunucu, veritabanı veya gerçek dosya yükleme servisi yoktur. Yönetim panelindeki kayıtlar `localStorage` ile aynı tarayıcı/profilinde demo amaçlı saklanabilir; seçilen dosyanın kendisi sunucuya yüklenmez. İletişim formu e-posta göndermez; yalnızca istemci tarafı akışı gösterir. Gerçek e-posta ve merkezi yönetim için backend gerekir.

## Test ve Yayınlama Adımları
- [ ] Masaüstü, tablet ve mobil genişliklerde sayfaları kontrol et.
- [ ] Ürün slider'ı, ürün galerileri, modallar, menü bağlantıları ve formları tarayıcıda dene.
- [ ] `sablon_kayit.xlsx` içindeki öğrenci numarasını doldur ve şablonun ders Excel listesinde kullanılabilirliğini doğrula.
- [ ] Öğrenci No: **[KULLANICIDAN GEREKLİ]**.
- [ ] Canlı URL: **[KULLANICIDAN GEREKLİ — yayın sonrası eklenecek]**.
- [ ] Siteyi bir web sunucusuna yayınla; canlı URL'yi Excel ve bu rapora ekle.
- [ ] Dersin istediği Excel listesine şablon kaydını gir ve proje raporunu belirtilen formatta teslim et.

## Teslim Öncesi Kullanıcı Kontrolü
| Madde | Durum |
|---|---|
| Öğrenci numarası | Kullanıcıdan gerekli |
| Şablonun ders Excel listesindeki uygunluğu | Kullanıcı tarafından doğrulanmalı |
| Canlı sunucuya yayınlama ve URL | Yayın sonrası eklenmeli |
| Demo dosyalarının gerçek/örnek dosya olarak sunulması | Örnek oldukları belirtilmeli |
| Gerçek telefon/sosyal medya bilgileri | Eklenmemiştir; doğrulanmış bilgi gerekirse kullanıcı sağlamalı |
