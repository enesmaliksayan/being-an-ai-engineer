# 1. gün: AI engineer ne yapar

## AI engineer nedir?
Modelleri sıfırdan geliştirmek yerine hazır modellerin üzerine uygulama geliştiren mühendistir. Hazır modeli API üzerinden ya da kendi sunucusunda barındırarak kullanır.

## 1. Üç rolün bir günü

| | AI engineer (Alice) | ML engineer (Mark) | Veri bilimci (Deniz) |
|---|---|---|---|
| **Yaklaşımı** | Önce ürün | Önce veri ve model | Önce soru |
| **Cevapladığı soru** | Kullanıcının işini nasıl çözerim? | Bu örnekte ne olacak? | Neden oldu, ne yapmalıyız? |
| **Gün içinde** | Prompt yazar, bağlam ve araç ekler, ölçer | Veriyi hazırlar, model eğitir, karşılaştırır | Dönemleri karşılaştırır, nedenleri araştırır |
| **Teslim ettiği** | Hazır modelle çalışan ürün | Tahmin yapan model | Analiz ve öneri |

### Alice: müşteri hizmetleri sohbet robotu
1. **Hazır modelle başlar.** Claude veya ChatGPT gibi bir modeli API üzerinden ya da açık kaynak bir modeli kullanır.
2. **Sistem promptunu yazar.** Bot şirketin üslubuyla konuşur.
3. **Şirket bilgilerine bağlar.**
   - **RAG:** Dokümanları parçalara ayırır ve indeksler. "İade süresi kaç gün?" gibi cevabı dokümanda yazan sorular için.
   - **Tool use:** Modeli sipariş sistemine bağlar. "Siparişim nerede?" gibi kişiye özel, değişen bilgiler için.
4. **Guardrail ekler.** Bot özel verileri ve şirket politikalarını sızdırmaz, yasaklı konularda cevap vermez.
5. **Gecikmeyi ve maliyeti iyileştirir.** Sistem promptunu kısaltır, popüler cevapları cache'ler.
6. **Gerekirse** modeli fine-tune eder.

### Mark: kart işlemlerinde dolandırıcılık (fraud) tespiti
1. **Veriyi hazırlar.** Kontrol eder, temizler, eksik değerleri giderir.
2. **Veriyi zamana göre ayırır.** Geçmişle eğitir, gelecekle test eder.
3. **Özellikleri çıkarır (feature engineering).**
   - Son bir ayda kaç sipariş geldi?
   - Son bir saatte bu kartla kaç işlem yapıldı?
   - Gönderim ülkesi ile kartın ülkesi eşleşiyor mu?
4. **Modeli eğitir ve karşılaştırır.** Regresyon, gradient boosting veya ağaç modelleri kullanır.
5. **Sınıf dengesizliğini çözer.** Dolandırıcılık nadir olduğu için ağırlıklandırma veya dikkatli örnekleme yapar. Yoksa model her şeye "dolandırıcılık değil" demeyi öğrenir.
6. **Test verisiyle ölçer.** Çok vaka yakalamak (recall) ister, ama yanlış alarmlar gerçek müşteriyi rahatsız eder (precision).
7. **Yayına alır.** Çevrim dışı ölçüm iyiyse önce sınırlı yayın yapar, gerçek kullanıcılarla çevrim içi ölçer, sonra herkese açar.

### Deniz: "Son üç ayda iade oranı neden arttı?"
1. Son üç ayı önceki aylarla karşılaştırır.
2. Olası nedenleri araştırır: İşlem sayısı arttı mı? Tedarik sürecinde bir değişiklik var mı?
3. SQL ve Python kullanır, farkın tesadüf olup olmadığını istatistikle test eder.
4. Yönetime analiz ve öneri sunar.

**Mark'tan farkı yöntem değil, amaç:** Deniz de model kurabilir, Mark da veriyi gözle inceler. Deniz geçmişi açıklayıp karar önerir. Mark ise her yeni örnek için otomatik tahmin yapan bir sistem kurar.

### Kısaca
Alice ve Mark'ın ikisi de ürün çıkarır, ama farklı yollardan. Alice pre-trained bir modelin üzerinde ürüne göre optimizasyon yapar. Mark modeli sıfırdan geliştirir ya da pre-trained bir modeli yeni verilerle tekrar eğitir.

## 2. Sorumluluklar
- **Hazır modelle ürün kurmak:** Claude API ile müşteri hizmetleri sohbet robotu geliştirmek.
- **Eval:** Test veri kümesi oluşturup doğruluğu, uygunluğu ve güvenliği ölçmek.
- **Güvenlik:** Veri sızıntısını ve yasaklı konulardaki cevapları guardrail ile önlemek.
- **Maliyet:** Sistem promptunu kısaltmak, popüler cevapları cache'lemek.

**Örnek eval: Prompt kısalınca bot bozuldu mu?**
1. Farklı sorulardan ve doğru cevaplarından oluşan bir test kümesi hazırla.
2. Eski ve yeni promptu aynı kümeyle, birden çok kez ölç.
3. Doğruluk belirlenen eşiğin üstündeyse ve maliyet düştüyse yayına al.

Tutarlı olmak doğru olmak değildir: cevap öncekiyle değil, beklenen doğru cevapla karşılaştırılır. Kontrolün çoğu otomatik yapılır, gözle kontrol küçük bir örneklemde kalır.

## Gereken yetenekler

**İkisi için de**
- Kod yazmak ve exception handling
- Version control, test ve CI/CD
- Sistem güvenliği

**AI engineer**
- **Model seçimi:** GPT-4, Claude ve Mistral gibi modellerin güçlü ve zayıf yönlerini bilip amaca uygun olanı seçmek.
- **Bağlam ve desenler (pattern):** Kullanım amacına uygun deseni seçmek, bağlamı iyileştirmek.
- **RAG:** Veriyi doğru parçalara bölmek, sıralamak, vektör veritabanında saklamak ve doğru parçaları getirmek. STAIR gibi yeni yöntemler, doküman yapısını kullanarak getirme adımını iyileştiriyor.
- **Ajanlar:** Araç kullanan, karar veren ve birden fazla adımı bağlayan sistemler kurmak.
- **MCP:** Ne olduğunu ve nasıl çalıştığını bilmek.
- **Eval:** Değerlendirme çerçeveleri ve test veri kümeleri oluşturmak.

**ML engineer**
- **Matematik:** Kalkülüs, doğrusal cebir ve istatistikte daha güçlü bir altyapı.
- **Algoritmalar:** Lineer regresyondan deep learning'e, iç işleyişi ve hangisinin ne zaman kullanılacağını bilmek.
- **Feature engineering:** Modele verilecek özellikleri tasarlamak.
- **Overfitting** gibi sorunları anlamak.
- **Hatanın nedenini bulmak:** Her şey kuralına göre yapılsa bile sonuç kötü olabilir, çünkü model istatistiksel karar verir.

## 3. Şu anki işimle hedef rol arasındaki üç fark
Şu an bir bankanın ödeme sistemleri ekibinde yazılım geliştiriciyim. Talebi analiz edip değişecek ekran ve tabloları bulan bir ajan geliştiriyorum. Farkları bu ajan üzerinden çıkardım.

| | Ben bugün | AI engineer | Planda hangi günler kapatır? |
|---|---|---|---|
| **Kullanıcı** | Ajanı yalnızca ben kullanıyorum, kişisel bir araç | Başkalarının, o yanlarında olmadan kullandığı bir ürün geliştirir | 18, 19, 111-112 |
| **Ölçüm** | Çıktıyı gözle kontrol ediyorum | Doğru cevabı belli bir test kümesiyle ölçer | 3, 20, 76-85 |
| **Güvenlik** | Ajan değişiklikten önce bana soruyor, tek koruma benim onayım | Onayın yanına otomatik guardrail, kısıtlı yetki ve testler koyar | 60, 71-75, 85 |

## Ödev: 6 ay sonra hangi işi yapıyor olacağım?
**Haziran 2027**

İş değiştirmeyi düşünmüyorum. 6 ay sonra da aynı bankada, büyük olasılıkla aynı ekipte olacağım. Pozisyonum yazılım geliştirme uzmanı olarak kalacak, ama ekip içinde teknik lider olarak görev yapacak ve bir **Applied AI Engineer** gibi çalışacağım.

Geliştirmeleri, analizleri, dokümanları ve iş birimi sunumlarını yapay zeka ajanlarıyla yürütebiliyor olacağım. Hazırladığım ajanı yalnızca ben değil, ekip arkadaşlarım da kendi geliştirmelerinde kullanacak.

Ajan şöyle çalışacak:
1. **Analiz:** Gelen talebi analiz edecek. Doğru analiz ettiğini eval testleriyle ölçeceğim, ardından bir insan gözden geçirip onaylayacak.
2. **Geliştirme:** Yalnızca işle ilgili dosyaları değiştirecek. İlgisiz dosyalara dokunmaması için guardrail'lar yazacağım.
3. **Yayın:** Kurumun CI/CD sürecini doğru yürütecek. Regresyon testleri ve eval'ler çalışacak, production'a geçmeden önce mutlaka insan onayı alınacak.


## Kendini yokla
**AI engineer ile ML engineer arasındaki temel fark nedir?**

ML engineer modelin geliştirilmesine odaklanır. AI engineer ise var olan modelin üzerine ürün inşa eder; gerekirse modelde fine-tuning gibi ufak ayarlamalar yapar.
