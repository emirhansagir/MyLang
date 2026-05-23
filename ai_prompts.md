# Yapay Zeka Prompt Raporu (ai_prompts.md)

Bu dökümanda, BIL206 Programlama Dillerinin Prensipleri Dönem Ödevi projesi sürecinde yapay zeka modelleriyle gerçekleştirilen tüm teknik etkileşimler, alınan kod destekleri ve entegrasyon aşamaları kronolojik olarak listelenmiştir.

---

### 📌 PROMPT 1: Özgün Dil Tasarımı ve Temel Yorumlayıcı Mimarisi
**Tarih:** 18 Mayıs 2026  

**Kullanıcı İstemi (Prompt):** "BIL206 Programlama Dillerinin Prensipleri dönem ödevim için Türkçe anahtar kelimelere sahip (`eger`, `degilse`, `iken`, `yazdir`) özgün bir programlama dili ve bu dili çalıştıracak Java tabanlı bir yorumlayıcı (interpreter) tasarlamak istiyorum. Bana Lexer, Parser ve Evaluator aşamalarını içeren modüler bir prototip kod hazırlar mısın?"

**Yapay Zeka Yanıtı ve Entegrasyon:** Projenin çekirdeğini oluşturan `TokenType` yapısı, kaynak kodu karakter karakter tarayan `Lexer` sınıfı, Soyut Sözdizim Ağacı (AST) düğümleri, *Recursive Descent Parser* mimarisi ve değişkenleri bellekte tutan sembol tablosuna (`Environment`) sahip `Evaluator` motoru tek bir dosya mimarisi halinde üretilmiştir. Bu kod yapısı IntelliJ IDEA ortamına aktarılarak projenin temeli atılmıştır.

---

### 📌 PROMPT 2: Dil Yeteneklerini Gösteren Kısa Örnek Senaryolar
**Tarih:** 20 Mayıs 2026  

**Kullanıcı İstemi (Prompt):** "Tasarladığım bu Türkçe yorumlayıcı dili özelinde, dilin yeteneklerini (atama, döngü, koşul, mantıksal operatörler) jüriye gösterebileceğim uzun olmayan 3 farklı kod örneği yazar mısın?"

**Yapay Zeka Yanıtı ve Entegrasyon:** Dilin sınırlarını test etmek amacıyla `Main` sınıfının içerisinden doğrudan çağrılabilecek 3 dinamik senaryo üretilmiştir:
1. **Örnek 1:** Temel aritmetik işlemler ve değişken atamaları (`kisaKenar`, `uzunKenar`, `alan`).
2. **Örnek 2:** `eger-degilse` koşul yapısı ve ilişkisel operatörler (`sayi > sinir`).
3. **Örnek 3:** Çok karakterli mantıksal VE (`^^`) ile eşitlik (`##`) operatörlerinin öncelik sırasını test eden karmaşık koşul bloğu.

---

### 📌 PROMPT 3: Komut Satırı Derleme Hataları ve Paket Yönetimi
**Tarih:** 21 Mayıs 2026  

**Kullanıcı İstemi (Prompt):** "Yazdığım Java kodunu terminalden derlemeye çalışırken `javac is not recognized as an internal or external command` hatası alıyorum. Sonrasında `java Main` yazdığımda ise `Could not find or load main class Main` hatası çıkıyor. Nedeni nedir?"

**Yapay Zeka Yanıtı ve Entegrasyon:** İlk hatanın Windows Ortam Değişkenleri (Path) üzerinde JDK `bin` klasörünün tanımlanmamasından kaynaklandığı belirlenmiş ve `Path` ayarları güncellenmiştir. İkinci hatanın ise kodun başındaki `package proje;` bildiriminden kaynaklandığı, paket kullanan sınıfların terminalde `java proje.Main` şeklinde çağrılması gerektiği çözülmüştür. Teknik süreçleri kolaylaştırmak adına IntelliJ IDEA geliştirme ortamına geçiş yapılmıştır.

---

### 📌 PROMPT 4: IntelliJ IDEA Üzerinde Dinamik Dosya Okuma Mimarisi
**Tarih:** 22 Mayıs 2026  

**Kullanıcı İstemi (Prompt):** "Terminal hatalarıyla uğraşmamak için projeyi IntelliJ IDEA'ya taşıdım. Hazırladığım `ornek1.txt` gibi harici dosyaları yorumlayıcıya parametre olarak verip nasıl çalıştırırım?"

**Yapay Zeka Yanıtı ve Entegrasyon:** `Main.java` içerisindeki gömülü test senaryoları temizlenerek, `args[0]` dizisi üzerinden harici dosyaları dinamik olarak okuyan (`Files.readAllBytes`) esnek bir `main` metodu yapısı kurgulanmıştır. IntelliJ içerisindeki *Run/Debug Configurations -> Program arguments* alanına `src/ornek1.txt` parametresi geçilerek harici metin dosyalarının yorumlanması tetiklenmiştir.

---

### 📌 PROMPT 5: "cannot find symbol (variable args)" Kapsam Hatası Çözümü
**Tarih:** 22 Mayıs 2026  

**Kullanıcı İstemi (Prompt):** "Main sınıfını güncelledikten sonra IntelliJ üzerinde `cannot find symbol - symbol: variable args` hatası alıyorum. Kod neden derlenmiyor?"

**Yapay Zeka Yanıtı ve Entegrasyon:** Yapılan hiyerarşik kod incelemesinde, `try-catch` bloğunun süslü parantezlerinin `{ }` yanlış hizalanması nedeniyle `args[0]` çağrısının `public static void main` metodunun dışına (sınıf kapsamına) taştığı tespit edilmiştir. Blok parantezleri düzeltilerek kod `main` metodu içerisine çekilmiş, IntelliJ üzerinde *Invalidate Caches* ve *Rebuild Project* adımları uygulanarak projenin sorunsuz çalışması ve yeşil "Run" butonu üzerinden temiz çıktı üretmesi sağlanmıştır.
📌 PROMPT 6: Harici .txt Dosyalarının IntelliJ İçinde Doğrudan Çalıştırılamaması Sorunu
Tarih: 23 Mayıs 2026

Kullanıcı İstemi (Prompt): "Örnek kodları .txt uzantılı dosyaya yazdım ve Java kodlarını sildim. Bütün sorunlar giderildi fakat IntelliJ üzerinde neden yeşil çalışma (Run) butonu gelmiyor?"

Yapay Zeka Yanıtı ve Entegrasyon: IntelliJ IDEA gibi entegre geliştirme ortamlarının düz metin dosyalarını (.txt) tek başına bir program gibi yürütemeyeceği, yeşil oynat butonunun sadece yürütülebilir main metoduna sahip Java dosyalarında aktif olacağı açıklandı. Çözüm olarak; tetikleyici motor olan Main.java dosyasına geri dönülmesi ve harici .txt dosyasının yolunun bu sınıfa argüman olarak beslenmesi kuralı projeye entegre edildi.

📌 PROMPT 7: Edit Configurations Ekranı Program Arguments Yapılandırması
Tarih: 23 Mayıs 2026

Kullanıcı İstemi (Prompt): "IntelliJ'de Run/Debug Configurations ekranını açtım. Buradaki alanları tam olarak nasıl doldurmam gerekiyor?"

Yapay Zeka Yanıtı ve Entegrasyon: Program arguments alanına doğrudan harici dosya isminin yazılmasının yeterli olmayacağı, projenin çalışma dizini (Working Directory) baz alınarak dosyanın durduğu tam göreceli konumun (Örn: src/ornek1.txt) yazılması gerektiği belirtildi. Ayrıca interpreter kodunun modern Java yapılarını sorunsuz derleyebilmesi için SDK ayarının Java 8 yerine güncel bir JDK sürümüne (JDK 17/21) çekilmesi gerektiği entegre edildi.

📌 PROMPT 8: Tek Dosya Mimarisi İçin Sınıf ve Dosya Adı Eşleşmesi Kontrolü
Tarih: 23 Mayıs 2026

Kullanıcı İstemi (Prompt): "Tüm yorumlayıcı katmanlarını tek bir dosyada birleştirmek istiyorum. Başlangıç yapım doğru mu, nelere dikkat etmeliyim?"

Yapay Zeka Yanıtı ve Entegrasyon: Java dilinin katı kuralı gereği, dosya adının içerideki public class tanımıyla birebir aynı olması gerektiği hatırlatıldı. Tüm aşamaların (Lexer, Parser, Evaluator) tek bir bütün halinde çalışabilmesi için dosya adı Main.java olarak güncellendi. İçerideki yardımcı sınıfların başındaki public erişim belirteçleri kaldırılarak, tek bir dosya içerisinden 3 farklı kısa test senaryosunun ardışık olarak koşturulabileceği nihai mimari koda yansıtıldı.

📌 PROMPT 9: Sabit Test Bloklarından Dinamik Örnek Çıktılarına Geçiş
Tarih: 24 Mayıs 2026 (Bugün) Kullanıcı İstemi (Prompt): "Kodu çalıştırdığımda ekrana sürekli eski gömülü test senaryolarının çıktıları (Test 1, Test 2, Test 3) geliyor. Sadece harici eklediğim ornek1.txt dosyasının sonucunu nasıl görebilirim?"

Yapay Zeka Yanıtı ve Entegrasyon: Main.java sınıfının içerisinde yer alan eski statik simülasyon bloklarının harici argüman okuma mantığını gölgelediği fark edildi. main metodu tamamen temizlenerek sadece args[0] üzerinden gelen dosya yolunu okuyup yorumlayıcı motoruna ileten dinamik yapıya geçiş yapıldı. Böylece harici örneklerin temiz bir şekilde çalıştırılması sağlandı.
