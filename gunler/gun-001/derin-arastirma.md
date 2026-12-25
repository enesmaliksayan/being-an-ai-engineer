# Derin araştırma: AI engineer rolü ilanlarda nasıl değişiyor?

**Soru:** AI engineer rolünün tanımı ve beklenen becerileri güncel ilanlarda nasıl değişiyor, Türkiye ile yurt dışı arasında ne fark var?
**Hazırlanma:** 25 Aralık 2026. Kaynak numaraları en sondaki listeye gider.

## Kısa cevap
Rol, sohbet botu ve prompt bilgisinden **ajan, bağlam ve ölçüm (eval) kuran yazılım mühendisliğine** kayıyor. Yurt dışında "AI engineer" ayrı bir rol olarak oturmuş görünüyor. İncelediğim az sayıdaki Türkiye ilanında ise unvan daha karışık: aynı "Yapay Zeka Mühendisi" adı hem LLM uygulaması hem klasik ML işi için kullanılıyor. Türkiye tarafı küçük bir örneklem, kesin sonuç sayma.

## 1. Rolün tanımı
- Yaygın tanım: AI engineer hazır modelin üzerine ürün kurar, ML engineer modeli eğitir ve işletir. Bu ayrım çoğunlukla işe alım ve eğitim bloglarına dayanıyor; resmi bir standart tanım bulamadım.
- OpenAI'ın "Applied AI Engineer" ilanı (9 Tem 2026) bu tanıma uyuyor: müşteriyle prototip ve pilot kurmak, model değerlendirmesi yapmak. Ajan mimarisi, context engineering, eval ve güvenliğe ilgi; Python, JavaScript, TypeScript veya benzeri bir dil; **8+ yıl** deneyim istiyor. [2]
- Anthropic'e göre AI ürün ekipleri için eval'lere sahip çıkmak, unit test'leri sürdürmek kadar rutin olmalı (9 Oca 2026). [3]

## 2. Yurt dışında ne değişti?
En sağlam veri: Stanford AI Index 2026, ABD'deki AI ilanları, Lightcast verisi, s. 207-208. [1]

| Beceri | 2024 (ilan) | 2025 (ilan) | AI ilanlarındaki payı |
|---|---|---|---|
| Agentic AI | 151 | 16.541 | %0,69 → %18,90 |
| AI agents | 1.310 | 15.217 | %5,98 → %17,39 |
| Prompt engineering | 6.152 | 22.227 | %6,20 → %10,07 |
| RAG | 2.885 | 12.609 | %2,91 → %5,71 |
| LangGraph | 194 | 4.294 | %0,89 → %4,91 |
| Context engineering | 9 | 703 | %0,01 → %0,32 |
| ChatGPT | 5.535 | 14.376 | %25,26 → %16,43 |
| Chatbot | 2.316 | 4.596 | %10,57 → %5,25 |

Generative AI ve ajan becerileri raporda iki ayrı grafikte. Payların paydaları farklı olabilir, iki grubu birbiriyle kıyaslama.

**Okuma:** ChatGPT ve chatbot ilanlarının sayısı arttı ama payı düştü. Talep, sohbet aracını tanımaktan görev yapan sistem kurmaya kayıyor; rapor da aynı yorumu yapıyor (s. 205).

**2026'da "AI engineer" ilanlarında geçen beceriler:**

| Beceri | InterviewStack [4], 3.835 ilan, 19 Kas 2026 | OneTwo Resume [5], 834 ilan, 23 Eki 2026 | LogicStack [6], 390 ilan, Tem 2026 |
|---|---|---|---|
| Python | %75 | %71 | %59 |
| LLM | %73 | %79 | %63 |
| Ajanlar | en az %61 | %19 ("agentic workflows") | %50 |
| RAG | %50 | %43 | %26 |
| Eval | en az %41 | %16 ("evaluation frameworks") | %56 |
| AWS | %38 | %36 | verilmemiş |
| Fine-tuning | %17 | %10'un altında | %26 |
| PyTorch | %18 | %15 | %33 |

**Deneyim:** Yıl belirten ilanların %38'i 5-7 yıl, %27'si 8+ yıl istiyor; %13'ü en fazla 2 yıl. [4] Başka bir çalışmada medyan 5 yıl, junior ilanların payı yaklaşık %1. [6]

**İletişim:** 500 ML ilanının %88,6'sında iş birliği, %72,2'sinde iletişim geçiyor (13 Kas 2026). Çalışma ML ilanlarını kapsıyor, doğrudan AI engineer'ı değil. [7]

## 3. Türkiye'de durum
**Pazar göstergeleri** (LinkedIn verisi, AI Index 2026) [1]
- Türkiye'nin 2025 göreli AI işe alım artışı %11,82. Yani AI işe alımı genel işe alımdan hızlı büyüdü. Bu, listedeki ülkeler arasında 11. sıra (s. 212).
- AI yetenek yoğunluğu 2019'dan 2025'e %75 arttı (s. 214). Türkiye yoğunlukta ilk 15'te yok; listenin 15. sırası %0,95.
- Net AI yetenek göçü 2025'te eksi: 10.000 LinkedIn üyesinde -0,30 (s. 216). Yani gelenden biraz fazla giden var.

**İncelediğim 2026 ilanları** (hepsi artık kapalı)

| İlan | Tarih | Deneyim | LLM | RAG | Ajan | Eval | Klasik ML | Dikkat çeken |
|---|---|---|---|---|---|---|---|---|
| TECHONE, Senior AI Engineer [8] | 4 Kas | 5+ yıl | ✓ | ✓ | ✓ | ✓ | – | On-premise ve bankacılık deneyimi tercih |
| Tibula, bankacılık projeleri [9] | 26 Oca | 2-4 yıl | ✓ | ✓ | – | – | ✓ | Python ve Java tercih |
| Ithinka, AI/ML Engineer [10] | 10 Kas | 3+ yıl | temel | – | – | – | ✓ | scikit-learn, XGBoost |
| Tosyalı Holding [11] | 17 Şub | belirsiz | – | – | – | – | ✓ | İleri İngilizce |

Ek olarak Türkiye'den uzaktan başvurulabilen bir ilan: **Gramian, Forward Deployed AI Engineer** (11 Kas). 6+ yıl, akıcı İngilizce, RAG, ajan, React/Next.js, Docker istiyor. [12]

## 4. Türkiye ile yurt dışı farkı

| | Yurt dışı | Türkiye (4 ilan, yalnızca ipucu) |
|---|---|---|
| Rolün sınırı | LLM uygulaması ve ajan ağırlıklı | LLM ve klasik ML iç içe; 4 ilanın 3'ü klasik ML istiyor |
| Eval | İlanların %16-56'sı | 4 ilanın 1'i |
| Ajan | Hızla artıyor | 4 ilanın 1'i |
| Deneyim | Çoğunlukla 5+ yıl | 2 ile 5+ yıl arası |

**Senin için:** Ödeme sistemleri geçmişin iki Türkiye ilanında karşılık buluyor (TECHONE, Tibula). TECHONE'un görevleri arasında analiz, kod üretimi ve test yapan SDLC ajanları da var; bu, geliştirdiğin ürüne çok benziyor.

## 5. Kaynakların çeliştiği yerler
1. **Eval ne kadar yaygın?** %16, en az %41 ve %56. Büyük olasılıkla sayım farkı: biri yalnızca "evaluation frameworks" ifadesini sayıyor.
2. **RAG:** %26 ile %50 arası. AI Index'te %5,71, çünkü o oran AI becerisi isteyen bütün ilanları kapsıyor, yalnızca AI engineer ilanlarını değil.
3. **Tanım:** Çoğu kaynak "hazır model kullanır" diyor. LinkedIn'in 2026 listesini aktaran haber ise rolü AI modeli geliştirip işletmek diye tanımlıyor ve PyTorch'u tipik beceriler arasında sayıyor (4 Şub 2026). [13]
4. **Junior oranı:** Yaklaşık %1 [6] ile, yıl belirten ilanlarda en fazla 2 yıl isteyen %13 [4]. Ölçtükleri şey aynı değil.

## 6. Emin olmadığım noktalar
- **Türkiye örneklemi çok küçük** ve rastgele seçilmedi. Türkiye'ye özgü geniş bir ilan analizi bulamadım. "Türkiye AI İş Piyasası Raporu 2026" adlı siteyi eledim: ilanları değil, mesleklerin AI'dan etkilenme puanını ölçüyor.
- Kariyer.net sayfaya erişime izin vermedi; oradaki güncel ilanlar eksik.
- [4], [5] ve [6] iş arama ürünü veya eğitim içeriği tanıtan sitelerin çalışmaları. Bir ilanda becerinin geçmesi, zorunlu olduğu anlamına gelmez.
- AI Index'in ilan verisi 2025'te bitiyor. 2026 için yıldan yıla karşılaştırma bulamadım.
- Bankaların kendi AI engineer ilanlarına ulaşamadım.
- Maaş karşılaştırması yapmadım; Türkiye için bulduğum rakamlar güvenilir değildi.

## Beş maddelik özet
1. Rolün merkezi sohbet botundan **ajanlara ve bağlama** kayıyor.
2. Temel üçlü: **Python, LLM uygulaması ve RAG**. Eval öne çıkıyor, fine-tuning daha az isteniyor.
3. Bu çoğunlukla giriş seviyesi bir rol değil; yıl belirten ilanların yaklaşık üçte ikisi **5+ yıl** istiyor. Yazılımcı geçmişin burada avantaj.
4. Baktığım Türkiye ilanlarında unvan daha karışık. **Unvana değil, iş tanımına bak.**
5. Türkiye'de AI işe alımı genelden hızlı büyüyor, ama ilanlara dair güvenilir veri az.

## Sırayla okuman gereken üç kaynak
1. **[InterviewStack, AI Engineer in 2026](https://interviewstack.io/blog/how-ai-is-changing-ai-engineer-2026):** Rolün bugünkü halini görmek için. Ürün satan bir site olduğunu unutma.
2. **[Stanford AI Index 2026, 4. bölüm](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_4_economy.pdf):** Yalnızca s. 205-208 ve 212. Değişimi asıl kaynağından görmek için.
3. **[Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents):** 1. günde takıldığın eval konusu için.

## Kaynaklar
1. [Stanford HAI, AI Index Report 2026, 4. bölüm](https://hai.stanford.edu/assets/files/ai_index_report_2026_chapter_4_economy.pdf), 2026
2. [OpenAI, Applied AI Engineer ilanı](https://jobs.thrivecap.com/companies/openai-3-3b1ed8d5-5b3a-45b4-af49-e30a27910b3b/jobs/85771199-applied-ai-engineer-api-platform-digital-natives), 9 Tem 2026
3. [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), 9 Oca 2026
4. [InterviewStack](https://interviewstack.io/blog/how-ai-is-changing-ai-engineer-2026), 8 Haz 2026, güncelleme 19 Kas 2026
5. [OneTwo Resume](https://www.onetworesume.com/skills/ai-engineer), veri 23 Eki 2026
6. [LogicStack / DEV Community](https://dev.to/ali_82f3409ed625e8ba8515b/ai-engineer-roadmap-2026-what-390-job-postings-actually-require-3jdo), 2 Kas 2026
7. [Azamnouri ve ark., arXiv 2611.18915](https://arxiv.org/abs/2611.18915), 13 Kas 2026 (yalnızca özeti okundu)
8. [TECHONE ilanı](https://freehire.me/jobs/senior-ai-engineer-agentic-ai-llm-techone-yazilim-ve-danismanlik-ticaret-anonim-sirketi-5cjvs4n5), 4 Kas 2026
9. [Tibula ilanı](https://www.techcareer.net/jobs/detail/yapay-zeka-muhendisi-4364757), 26 Oca 2026
10. [Ithinka ilanı](https://freehire.me/jobs/ai-ml-engineer-data-science-ithinka-information-technologies-l6cct6yj), 10 Kas 2026
11. [Tosyalı Holding ilanı](https://www.techcareer.net/jobs/detail/yapay-zeka-muhendisi-4382280), 17 Şub 2026
12. [Gramian ilanı](https://freehire.me/jobs/forward-deployed-ai-engineer-python-llms-rag-geo-turkey-croatia-czech-rep-gramian-consulting-group-lcxe6kcn), 11 Kas 2026
13. [@IT, LinkedIn Jobs on the Rise 2026 haberi](https://atmarkit.itmedia.co.jp/ait/articles/2602/04/news048.html), 4 Şub 2026
