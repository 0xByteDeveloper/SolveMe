# SolveMe — Metin2 Araştırma Deposu

Bu depo iki paralel araştırma hattını içerir:

## 1) `metin2-research/` — Clientless & Cheat SOURCE Kataloğu

GitHub'da (ve GitHub dışında) Metin2 ile ilgili tüm **clientless bot, cheat, injector, bot ve yardımcı araç** kaynak kodu projelerinin kataloğu.

| Dosya | İçerik |
|---|---|
| `v1/Metin2_Clientless_Cheat_Repo_Listesi.md` | 1.858 repo'luk tam Markdown listesi (v1) |
| `v1/Metin2_Clientless_Cheat_Arastirma_Raporu.docx` | 15 sayfalık analiz raporu (Word) |
| `v1/Metin2_Clientless_Cheat_Arastirma_Raporu.pdf` | Analiz raporu (PDF) |
| `v1/Metin2_Clientless_Cheat_Repo_Katalogu.xlsx` | 10 sayfalık Excel kataloğu + grafikler |
| `v2/` | Loop v2 derin araştırma çıktıları (oyun adı, repo, açıklama, son güncelleme, güç puanı) |

**v2 güç puanı (0-100):** kategori ağırlığı + yıldız/fork logaritması + güncellik + README/boyut/kalite sinyalleri + anahtar kelime bonusları - fork cezası. Detay `v2/` içindeki metodoloji bölümünde.

## 2) `research-checkpoints/` — Binary Teşhis Araştırması (önceki loop)

"CSingleton::Instance() NEVER DECLARED" binary teşhis kuralı, globalmetin derleme analizi, Astra2 lead'i vb. — checkpoint döngüsü ile üretilmiş bulgular.

## Loop Mühendisliği Günlüğü

Her loop turu `LOOP_LOG.md` içine zaman damgasıyla işlenir: başlangıç zamanı, görev maddeleri, API çağrı sayısı, geçen süre ve sonraki görev listesi.
