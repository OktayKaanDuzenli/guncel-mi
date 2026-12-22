# Güncel mi?

Bilgisayarındaki programları, sürücüleri, Store uygulamalarını ve oyunları kendisi bulur, hangisinin yeni sürümü çıktığını söyler. İstersen güncellemeyi buradan başlatır, istersen programın resmî sayfasını açar. Sen onaylamadan hiçbir şey kurmaz ve silmez.

## Açmak
1. `GuncelMi-3.2.0.exe` dosyasını indir (dosyaya tıkla, sonra sağ üstteki indirme düğmesi).
2. Kalıcı bir klasöre koy, istersen adını `GuncelMi.exe` yap ve çift tıkla.
3. Dosya imzasız olduğu için Windows "Windows kişisel bilgisayarınızı korudu" diyebilir: **Ek bilgi > Yine de çalıştır**.

Eski sürüm kullanıyorsan yalnızca exe'yi değiştirmen yeter; ayarların ve geçmişin kalır.

## Güncellemek
Ana ekran sıradaki güncellemeyi önerir. Üç yol var:

- **Güncelle:** önce ne çalışacağını gösterir. Onaylarsan ayrı bir pencerede Windows'un kendi paket yöneticisi winget çalışır. Sözleşme ya da yönetici izni sorulursa yanıtı sen verirsin. Bitince uygulama Windows'taki sürüme bakıp gerçekten güncellenip güncellenmediğini yazar.
- **Sırayla güncelle:** birden çok program bekliyorsa listeden seçersin, her biri kendi penceresinde sırayla güncellenir. İstediğin an durdurabilirsin.
- **Sayfasını aç:** programın kendi sayfasına götürür. winget'in kuramadığı programlarda yalnızca bu düğme vardır.

Bir sürümü istemiyorsan programa tıkla, **Bu sürümü atla** de.

## Kısayollar
`Ctrl+F` arama, `F5` yeniden kontrol, ok tuşları listede gezinme, `Esc` kapatma.

## Uygulamanın kendisi nasıl güncellenir
Yeni bir GuncelMi çıkınca ekranın üstünde haber verilir. **Güncelle** dersen iner, denetlenir, eskisinin yerine geçer ve uygulama yeniden açılır. Sen basmadan inmez. Dosya, https://github.com/OktayKaanDuzenli/guncel-mi adresinden gelir.

## 3.2 ile değişenler
Bu sürümde uygulama bilerek bozulmaya çalışıldı, çıkan hatalar düzeltildi.

Doğru bilgi:
- Firefox ESR, "1, 2, 3, 0" ya da "1.2.3-win64" gibi yazılmış numaralar ve aynı GitHub sayfasını paylaşan başka ürünler yüzünden güncel programa yanlışlıkla "eski" denebiliyordu. Artık denmiyor; emin olunamıyorsa "Bilinmiyor" yazıyor.
- Yüklü numara, programın beta gibi başka bir dağıtımının son sürümüyse bu ayrıntıda yazıyor.
- Bilgisayarın saati bir ara ileri gittiyse eski katalog taze sanılmıyor. Yarım kalmış katalog kullanılmıyor.

Dayanıklılık:
- Adında uzun ve garip bir klasör yolu geçen tek bir program kontrolü sonsuza kadar durdurabiliyordu.
- Elektrik kesintisi ayarları ve geçmişi silmiyor; ikisinin de yedeği var.
- Uygulamaya hızla iki kez tıklayınca iki kopya açılmıyor.
- Yavaş internette büyük indirmeler 90 saniyede kesilmiyor. Bağlantı yoksa gelince kendiliğinden yeniden deneniyor.
- GuncelMi'nin yeni bir sürümü bilgisayarda açılamazsa eskisi kendiliğinden geri geliyor.
- Kurulum sırasında bir programın önce "kaldırıldı" sonra "eklendi" yazması yerine tek "güncellendi" yazıyor.
- Tanı metninde Windows kullanıcı adı görünmüyor.

Yeni:
- **Sırayla güncelle:** listeden seçtiğin programlar birer birer güncellenir, istediğin an durdurursun.
- Ayrıntıda üreticinin sürüm notu ("Bu sürümde ne değişti").

## 3.1 ile değişenler
- GuncelMi kendi yeni sürümünü haber veriyor ve tek tıkla kendini güncelliyor.
- Windows Update'teki NVIDIA sürücü önerisinin bazen listeye yansımaması düzeltildi.

## 3.0.1 ile değişenler
- Sayfa artık çok küçük açılmıyor; ekranın ölçeğine göre çiziliyor.
- Yenisi zaten yüklü olan eski Visual C++ ve .NET parçaları güncelleme diye gösterilmiyor. Bunlar yan yana durur, silme.
- winget "yeni sürüm yok" derse uygulama bunu hatırlıyor ve aynı güncellemeyi yeniden önermiyor.
- Numarası farklı düzende olan programlara (örneğin Epic Games Launcher) "eski" yerine "Bilinmiyor" deniyor.

## 3.0 ile değişenler
- Yeni ana ekran: tek bir önerilen güncelleme önde, diğerleri sırada.
- Uygulamanın kendi penceresi var; yerini ve boyutunu hatırlar. Açılamazsa kendiliğinden tarayıcı penceresine geçer.
- Güncellemeler uygulamanın içinden başlatılabiliyor.
- "Windows açılınca kontrol et" açıksa yeni güncellemeler pencere yerine bildirimle haber verilir.
- NVIDIA ekran kartının yeni sürücüsü Windows Update'te varsa gösterilir; NVIDIA'nın sitesine sorulmaz.
- Simgeler daha net, simgesi bozuk programlarda asıl programın simgesi aranır.

## Son sürüm nereden geliyor
| Ne | Kaynak | Kim yönetiyor |
|---|---|---|
| Chrome, Firefox, Edge, VS Code | üreticinin sürüm servisi, olmazsa winget kataloğu | üreticinin kendisi |
| Diğer programlar | winget kataloğu (winget-pkgs) | Microsoft denetler, kayıtları üreticiler ve gönüllüler ekler; birkaç gün geriden gelebilir |
| Katalogda olmayanlar | programın GitHub sürümleri (varsa) | programın geliştiricisi |
| Store uygulamaları | Microsoft Store kataloğu, olmazsa winget kataloğu | Microsoft |
| Windows | Windows Update, olmazsa Microsoft'un sürüm sayfası | Microsoft |
| NVIDIA ekran kartı | Windows Update'in sunduğu sürücü; NVIDIA'nın sitesinde daha yenisi olabilir | Microsoft, NVIDIA |
| ASUS | sorulmaz, resmî sayfa açılır (koşulları otomatik sorguyu yasaklıyor, Ayarlar'dan açılabilir) | ASUS |
| Steam oyunları | Steam'in bilgisayardaki kaydı | Steam |

## Paylaşmadan önce
- `LISANSLAR.txt` dosyasını da birlikte ver.
- "NVIDIA ve ASUS'a otomatik sor" kapalı kalsın.
- Uygulamanın Microsoft, NVIDIA, ASUS ya da listelenen üreticilerle bağı yoktur.

Verileri `%LOCALAPPDATA%\GuncelMi` klasöründe tutar. Silmek için önce Ayarlar'dan "Windows açılınca kontrol et" seçeneğini kapat, sonra o klasörü ve exe'yi sil.

## Sorun olursa
- Pencere hiç açılmazsa: `%LOCALAPPDATA%\GuncelMi\gunluk.txt` dosyasında nedeni yazar.
- "Uygulama kapandı" yazarsa: pencereyi kapatıp exe'yi yeniden aç.
- "Güncelle" düğmesi hiç yoksa: bilgisayarda winget yoktur. Microsoft Store'daki "Uygulama Yükleyicisi" ile gelir.

## Lisanslar
Ad sadeleştirme kuralları ve `testdata/*.txt` Microsoft'un winget-cli projesinden (MIT lisansı) alınmıştır. Yazı tipi Figtree, SIL Open Font License (`LISANSLAR.txt`).
