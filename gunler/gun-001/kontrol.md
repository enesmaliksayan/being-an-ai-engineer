# 1. gün: kontrol

**Durum:** tamam (25 Aralık 2026)

| Madde | Sonuç | Gerekçe |
|---|---|---|
| Üç rolün bir günü | Tamam | Tablo ve üç örnek gün yazıldı. Veri bilimci kısmı yardımla düzeltildi. |
| Sorumluluklar | Tamam | Dört sorumluluk da örnekli. Eval yardımla düzeltildi. |
| Üç fark | Tamam | Kendi ajanı üzerinden çıkarıldı, günlere bağlandı. Cümleler birlikte kuruldu. |
| Ödev: 6 ay sonra | Tamam | Hedef, proje ve çalışma biçimi somut. Ölçülebilir hedef henüz yok. |
| Kendini yokla | Tamam | Temel farkı kendi cümleleriyle doğru anlattı. |

## Sınama
**25 Aralık 2026, "Beni sına" promptu.** Odak: iş tanımından rolü bulmak.

| Soru | Konu | Sonuç |
|---|---|---|
| 1 | Doküman asistanı ilanı | Doğru |
| 2 | "Yapay Zeka Mühendisi" başlıklı ML ilanı | Doğru |
| 3 | Yarıda bırakma oranı senaryosu | İpucuyla doğru (önce "data engineer" dedi) |
| 4 | Fraud kodu incelemesi | Rol doğru, iki hata bulunamadı |
| 5 | Müşteri ofisinde çalışan mühendis | Rol doğru, fark ipucuyla doğru |
| 6 | Dört rolü karıştıran ilan | Doğru, 1. madde kararsız |

**Güçlü yanı:** Unvana değil işe bakıyor. Altı soruda da rolleri büyük ölçüde doğru ayırdı.

## Eksikler ve tekrar edilecekler
**Yarın (26 Aralık 2026) tekrar edilecek üç madde:**
1. **Accuracy tuzağı:** Nadir olayda accuracy yanıltır. Recall: gerçek vakaların kaçını yakaladık? Precision: "vaka" dediklerimizin kaçı doğruydu?
2. **Zamana göre bölme:** Zamanla değişen veride rastgele bölme, modele geleceği gösterir. Geçmişle eğit, gelecekle test et.
3. **Veri mühendisi ile veri bilimci:** Veri mühendisi veriyi hazır eder, veri bilimci veriden cevap çıkarır.

**Ayrıca:** LLM kullanan bir servis geliştirmek AI engineer işidir. Veri bilimci aynı sınıflandırmayı tek seferlik bir analiz için yapabilir. Farkı teslim edilen şey belirler: servis mi, rapor mu?
