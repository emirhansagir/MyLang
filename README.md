# MyLang Programlama Dili ve Yorumlayıcısı (Interpreter)
Bu proje, **BIL206 - Programlama Dillerinin Prensipleri** dersi kapsamında geliştirilmiş, harici hiçbir kütüphane (ANTLR, Lex/Yacc vb.) kullanılmadan tamamen sıfırdan **Java** diliyle yazılmış bir sözcüksel analizci (Lexer), sözdizimsel analizci (Parser/AST) ve çalışma zamanı motoruna (Evaluator) sahip özgün bir yorumlayıcı (interpreter) projesidir.
---
## 1. Dilin Genel Özellikleri (MyLang)
MyLang, geleneksel programlama dillerinden farklı ve kendine has sözdizimsel (syntax) kurallara sahip Türkçe tabanlı bir dildir:
*   **Türkçe Anahtar Kelimeler:** C-tipi dillerdeki kontrol ifadeleri Türkçe karşılıklarıyla değiştirilmiştir.
    *   `if` $\rightarrow$ `eger`
    *   `else` $\rightarrow$ `degilse`
    *   `while` $\rightarrow$ `iken`
    *   `print` $\rightarrow$ `yazdir`
    *   `true` $\rightarrow$ `dogru`
    *   `false` $\rightarrow$ `yanlis`
*   **Nokta ile Satır Sonu (.):** İfadelerin bittiğini belirtmek için alışılmış noktalı virgül (`;`) yerine nokta (`.`) karakteri zorunludur (Örn: `x = 5.`).
*   **Soru İşareti (?) Blok Yapısı:** Süslü parantezler (`{ }`) yerine blok sınırları soru işaretleri (`? ... ?`) ile açılıp kapatılır.
*   **Özgün Operatörler:** Mantıksal ve karşılaştırma operatörleri kendine has simgelerden oluşur:
    *   `==` (Eşit mi?) $\rightarrow$ `##`
    *   `!=` (Eşit değil mi?) $\rightarrow$ `$$`
    *   `&&` (Mantıksal VE) $\rightarrow$ `^^`
    *   `||` (Mantıksal VEYA) $\rightarrow$ `££`
*   **Veri Tipleri:** Yalnızca tam sayılar (Integer) ve mantıksal (Boolean) tipler desteklenmektedir.
---
## 2. EBNF Gramer Yapısı (Extended Backus-Naur Form)
MyLang dilinin sözdizimi ve operatör öncelik hiyerarşisi (en yüksek öncelikten en düşüğe doğru) aşağıdaki EBNF kuralları ile tanımlanmıştır:
|
 Kural Adı 
|
 Tanım (EBNF) 
|
 Açıklama 
|
|
:---
|
:---
|
:---
|
|
**
Program
**
|
`{ Statement }`
|
 Program, sıfır veya daha fazla ifadenin ardı ardına gelmesidir. 
|
|
**
Statement
**
|
`AssignmentStatement \| IfStatement \| WhileStatement \| PrintStatement`
|
 Dilin çalıştırılabilir temel komut yapılarıdır. 
|
|
**
AssignmentStatement
**
|
`Identifier "=" Expression "."`
|
 Değişken atama satırı. Sonu 
`.`
 ile biter. 
|
|
**
IfStatement
**
|
`"eger" "(" Expression ")" Block [ "degilse" Block ]`
|
 Koşul bloğu (
`eger`
 ve isteğe bağlı 
`degilse`
). 
|
|
**
WhileStatement
**
|
`"iken" "(" Expression ")" Block`
|
 Koşullu döngü yapısı (
`iken`
 döngüsü). 
|
|
**
PrintStatement
**
|
`"yazdir" "(" Expression ")" "."`
|
 Ekrana yazdırma fonksiyonu. Sonu 
`.`
 ile biter. 
|
|
**
Block
**
|
`"?" { Statement } "?"`
|
 Kod bloğu başlangıç ve bitişini 
`?`
 sembolleri belirler. 
|
|
**
Expression
**
|
`LogicalOrExpr`
|
 En genel ifade yapısıdır. 
|
|
**
LogicalOrExpr
**
|
`LogicalAndExpr { "££" LogicalAndExpr }`
|
 Mantıksal VEYA (
`££`
) işlemi (en düşük öncelikli). 
|
|
**
LogicalAndExpr
**
|
`EqualityExpr { "^^" EqualityExpr }`
|
 Mantıksal VE (
`^^`
) işlemi. 
|
|
**
EqualityExpr
**
|
`RelationalExpr { ( "##" \| "$$" ) RelationalExpr }`
|
 Eşitlik (
`##`
) ve Eşitsizlik (
`$$`
) karşılaştırmaları. 
|
|
**
RelationalExpr
**
|
`AdditiveExpr { ( "<" \| ">" ) AdditiveExpr }`
|
 İlişkisel (
`<`
, 
`>`
) karşılaştırmalar. 
|
|
**
AdditiveExpr
**
|
`MultiplicativeExpr { ( "+" \| "-" ) MultiplicativeExpr }`
|
 Toplama (
`+`
) ve Çıkarma (
`-`
) aritmetik işlemleri. 
|
|
**
MultiplicativeExpr
**
|
`PrimaryExpr { ( "*" \| "/" ) PrimaryExpr }`
|
 Çarpma (
`*`
) ve Bölme (
`/`
) işlemleri (en yüksek aritmetik öncelik). 
|
|
**
PrimaryExpr
**
|
`Identifier \| Number \| "dogru" \| "yanlis" \| "(" Expression ")"`
|
 Temel değerler, değişken çağrıları veya parantez öncelikleri. 
|
|
**
Identifier
**
|
`Letter { Letter \| Digit }`
|
 Harf veya alt çizgi ile başlayan değişken adları. 
|
|
**
Number
**
|
`Digit { Digit }`
|
 Tam sayıları ifade eden rakam dizileri. 
|
---
## 3. Proje Klasör Yapısı
```text
mylang/
│
├── README.md               # Proje tanıtım ve kılavuz dökümanı (Bu dosya)
│
├── src/
│   └── Main.java           # Lexer, Parser, AST, Evaluator ve çalıştırıcı kodları
│
└── examples/
    ├── fark1_satir_sonu.mylang   # Nokta ile satır sonu ve Türkçe kelime örneği
    ├── fark2_bloklar.mylang      # Soru işaretleri ile sarılmış koşul bloğu örneği
    └── fark3_operatorler.mylang  # Özel mantıksal ve karşılaştırma operatörleri örneği
```
---
## 4. Kurulum ve Çalıştırma Kılavuzu
### Gereksinimler
*   Bilgisayarınızda **Java JDK 8** veya daha üzeri bir sürümün yüklü ve çevre değişkenlerine (PATH) tanımlı olması gerekir.
### Adım 1: Derleme
Komut satırından (Terminal/CMD) projenin kaynak kodunun bulunduğu `src` klasörüne girin ve dosyayı derleyin:
```bash
cd mylang/src
javac Main.java
```
### Adım 2: Örnek Kodları Çalıştırma
Derleme işlemi bittikten sonra, `Main` sınıfına parametre olarak çalıştırmak istediğiniz `.mylang` dosyasının yolunu vererek yorumlayıcıyı tetikleyebilirsiniz:
*   **1. Örnek: Satır Sonu ve Kelime Testi**
    ```bash
    java Main ../examples/fark1_satir_sonu.mylang
    ```
    *Beklenen Çıktı:*
    ```text
    100
    dogru
    ```
*   **2. Örnek: Koşul ve Blok Yapısı Testi**
    ```bash
    java Main ../examples/fark2_bloklar.mylang
    ```
    *Beklenen Çıktı:*
    ```text
    yanlis
    ```
*   **3. Örnek: Karşılaştırma ve Mantıksal Operatör Testi**
    ```bash
    java Main ../examples/fark3_operatorler.mylang
    ```
    *Beklenen Çıktı:*
    ```text
    dogru
    yanlis
    ```
---
## 5. Hata Yönetimi (Error Handling)
MyLang yorumlayıcısı, kaynak kod üzerinde iki katmanlı hata denetimi gerçekleştirir:
1.  **Sözdizimsel Hatalar (Syntax Errors):** Kodun gramer kurallarına uymaması halinde (örn. satır sonundaki noktanın unutulması, parantezlerin eşleşmemesi, blok açma/kapatma sembollerinin eksikliği) hatanın gerçekleştiği **Satır** ve **Sütun** bilgisi ekrana basılarak program sonlandırılır.
2.  **Çalışma Zamanı Hataları (Runtime & Semantic Errors):** Kodun dilbilgisi doğru olmasına rağmen anlamsal olarak geçersiz işlemlerde (örn. tanımlanmamış bir değişkenin okunmaya çalışılması, sıfıra bölme yapılması, sayısal bir değerle mantıksal değerin toplanmaya çalışılması) hatanın yeri tespit edilerek detaylı bir hata mesajı verilir.
