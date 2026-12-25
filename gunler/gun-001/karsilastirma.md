# Karşılaştır ve karar ver: dört rol

**Konu:** AI engineer, ML engineer, veri bilimci ve forward deployed engineer (FDE)
**Hazırlanma:** 25 Aralık 2026. Kaynak numaraları en sondaki listeye gider.

## Tek tablo

| | AI engineer | ML engineer | Veri bilimci | Forward deployed engineer |
|---|---|---|---|---|
| **Ne yapar?** | Hazır modelin üzerine ürün kurar | Kendi verisiyle model eğitir ve işletir [1] | Veriyi analiz eder, karar önerir [2] | Ürünü müşterinin ortamında, müşteriyle birlikte çalışır hale getirir [3] |
| **Ne zaman seçilir?** | Sorun metin, doküman veya iş akışıysa ve hazır model yetiyorsa [1] | Ürün kendi verine dayanan tahmine bağlıysa: fraud, talep tahmini [4] | "Neden oldu, ne yapmalıyız?" sorusuna cevap gerekiyorsa | Büyük kurumlara, yerinde kurulum isteyen bir ürün satıyorsan [3] |
| **Güçlü yanı** | Hızlı sonuç; bir fikri günler içinde deneyebilir [4] | Hazır modelin iyi çözemediği tahmin işlerinde daha uygun model [1] | Yanlış şeyi geliştirmeden önce doğru soruyu buldurur | Gerçek müşteri sorununu yerinde görür ve çözer |
| **Zayıf yanı** | Tahmin işinde de LLM kullanmaya kayabilir [1]; model sağlayıcısına bağımlılık | Basit işi fine-tuning ile gereksiz büyütebilir [1] | Çıktısı çoğunlukla analizdir, tek başına ürün değildir | Seyahat ve hızlı çözüm baskısı [3]; müşteriye özel iş ürüne dönmeyebilir |
| **Maliyet** (ABD, ilanlardaki medyan yıllık taban maaş) | 173.400 $ (699 ilan) [5] | 208.100 $ (1.207 ilan) [6] | 170.000 $ (1.223 ilan) [7] | 184.700 $ (286 ilan) [8] |
| **Ek maliyet** | Token ve API | Eğitim, GPU, veri hazırlama | Veri altyapısı | Seyahat, müşteri başına mühendis zamanı |
| **Öğrenme yükü** (yazılımcı için) | **Orta:** prompt, RAG, ajan, eval | **Yüksek:** matematik, istatistik, eğitim, MLOps | **Orta-yüksek:** istatistik, deney tasarımı, iş bilgisi | **Yüksek:** AI engineer becerileri + entegrasyon + müşteri iletişimi |
| **İşletme yükü** | **Orta:** eval, guardrail, gecikme, token maliyeti [1] | **Yüksek:** veri hattı, drift takibi, yeniden eğitim [1] | **Düşük:** rapor ve panoların güncelliği | **Yüksek:** her müşteride ayrı ortam, yetki ve destek |
| **Güncel araç sürümleri** [9] | anthropic 2.25.0, langgraph 1.3.6, mcp 2.4.1 | torch 2.16.0, scikit-learn 1.10.0, mlflow 3.19.0 | pandas 3.1.2, statsmodels 0.15.0 | AI engineer araçları + fastapi 0.168.4 |

**Tabloyu okurken:**
- Rollerin sürümü olmaz. Son satırda her rolün kullandığı örnek Python paketlerinin 25 Aralık 2026'daki sürümleri var.
- Öğrenme ve işletme yükü için ölçülmüş bir veri bulamadım. **Düşük, orta, yüksek** dereceleri kaynaklardaki iş tanımlarına dayanan benim değerlendirmem. Kaynak numarası olmayan hücreler de öyle.
- Maaşlar aynı sitenin ilan analizlerinden, bu yüzden birbiriyle kıyaslanabilir. Sayım tarihleri farklı: FDE Haziran, diğerleri Kasım-Aralık 2026. Türkiye maaşı değiller.

## Üç durum için öneri

### 1. Küçük ekip: AI engineer
Ürün geliştirebilen, eval ve backend bilen kıdemli bir AI engineer ile başla. İki işe alım kaynağı da erken aşamada bunu öneriyor. [4] [10]

**Fikrimi değiştirecek koşullar:**
- Ürünün özü kendi verinle tahminse (fraud gibi) → **ML engineer**
- Kullanılabilir verin yoksa → önce **veri mühendisi** [10]
- İhtiyaç birkaç basit API çağrısıysa → mevcut **yazılımcın** yeter [10]

### 2. Orta ölçekli şirket: AI engineer + veri bilimci, gerekirse ML engineer
AI engineer'ı bir ürün ekibinin içine koy. Neyin işe yaradığını ölçmek için veri bilimciyle çalıştır. ML engineer'ı ancak kanıtlanmış bir tahmin ihtiyacı çıkınca ekle.

**Fikrimi değiştirecek koşullar:**
- Zaten çalışan tahmin modellerin varsa → **ML engineer** baştan şart; modeller bakımsız kalırsa sessizce bozulur [11]
- Az sayıda büyük kuruma satıyorsan ve her kurulum özel iş istiyorsa → **FDE** ekle
- LLM faturası veya veri gizliliği kendi modelini barındırmayı gerektiriyorsa → **ML engineer** öne geçer

### 3. Tek kişilik proje: AI engineer gibi çalış
Hazır modeli API ile kullan, 20-50 örnekli küçük bir eval kümesi kur, model eğitme. Tek başına en ağır yük eğitim ve yeniden eğitim hattını işletmek olur. Bu öneri benim çıkarımım; kaynaklar tek kişilik projeyi ayrıca ele almıyor.

**Fikrimi değiştirecek koşullar:**
- Kural veya basit kod işi görüyorsa → **hiç model kullanma**. Google da ML şart değilse onsuz başlamayı öneriyor. [11]
- Sorun tablo verisiyle tahminse → scikit-learn ile **küçük bir klasik model**
- Eval, prompt ve RAG'e rağmen hedefin altında kalıyorsa ve elinde yeterli etiketli veri varsa → **fine-tuning**

## Kaynakların çeliştiği yer
**AI engineer mı, ML engineer mı daha çok kazanıyor?** İlan analizinde ML engineer önde (208.100 $ ve 173.400 $). İşe alım şirketi KORE1'in kendi verisinde ise AI engineer önde: kıdemlide 200-300 bin $, ML engineer'da 180-240 bin $. [1] KORE1'in verisi bağımsız olarak doğrulanamıyor ve şirket bu rolleri yerleştirerek para kazanıyor.

## Emin olmadığım noktalar
- [1], [4] ve [10] işe alım şirketlerinin yazıları, [5]-[8] ise iş arama ürünü satan bir sitenin analizleri.
- FDE'yi "eski çözüm mühendisliğinin yeni adı" sayanlar da var. [3]
- Türkiye için güvenilir maaş ve FDE verisi bulamadım.

## Kaynaklar
1. [KORE1, AI Engineer vs ML Engineer](https://www.kore1.com/ai-engineer-vs-ml-engineer/), güncelleme 21 Eki 2026
2. [BLS, Data Scientists](https://www.bls.gov/ooh/math/data-scientists.htm), 30 Kas 2026. Ülke geneli medyan 120.230 $ (May 2025); ilan medyanından düşük, çünkü tüm çalışanları kapsıyor
3. [Wikipedia, Forward deployed engineer](https://en.wikipedia.org/wiki/Forward_Deployed_Engineer), 19 Kas 2026
4. [Uplers, ML Engineers vs AI Engineers](https://www.uplers.com/blog/ml-engineers-vs-ai-engineers/), 7 Ağu 2026
5. [InterviewStack, AI Engineer](https://interviewstack.io/blog/how-ai-is-changing-ai-engineer-2026), 19 Kas 2026
6. [InterviewStack, ML Engineer](https://interviewstack.io/blog/how-ai-is-changing-machine-learning-engineer-2026), 14 Ara 2026
7. [InterviewStack, Data Scientist](https://interviewstack.io/blog/how-ai-is-changing-data-scientist-2026), 4 Ara 2026
8. [InterviewStack, Forward Deployed Engineer](https://interviewstack.io/blog/what-is-a-forward-deployed-engineer-2026), 26 Haz 2026
9. PyPI, 25 Ara 2026: [anthropic](https://pypi.org/project/anthropic/), [langgraph](https://pypi.org/project/langgraph/), [mcp](https://pypi.org/project/mcp/), [torch](https://pypi.org/project/torch/), [scikit-learn](https://pypi.org/project/scikit-learn/), [mlflow](https://pypi.org/project/mlflow/), [pandas](https://pypi.org/project/pandas/), [statsmodels](https://pypi.org/project/statsmodels/), [fastapi](https://pypi.org/project/fastapi/)
10. [KORE1, How to Hire Your First AI Engineer](https://www.kore1.com/hire-first-ai-engineer/), güncelleme 21 Eki 2026
11. [Google, Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml), tarihi belirtilmemiş
