# SolveMe — Metin2 Araştırma Deposu

Bu depo iki paralel araştırma hattını içerir:

## 1) `metin2-research/` — Clientless & Cheat SOURCE Kataloğu

GitHub'da (ve GitHub dışında) Metin2 ile ilgili tüm **clientless bot, cheat, injector, bot ve yardımcı araç** kaynak kodu projelerinin kataloğu.

| Dosya | İçerik |
|---|---|
| `v1/` | İlk tur: 1.858 repo'luk liste + rapor (docx/pdf) + Excel katalog |
| `v2/Metin2_Clientless_Cheat_Repo_Listesi.md` | **2.791 doğrulanmış repo** — oyun adı, repo, açıklama, son güncelleme, güç puanı (0-100) ile tam liste |
| `v2/Metin2_Clientless_Cheat_Repo_Listesi.docx` | Aynı listenin sıralanabilir Word tablosu (2.791 satır) |
| `v2/Metin2_Clientless_Cheat_Repo_Katalogu_v2.xlsx` | Filtreli Excel katalog + grafikler (kategori, dil, güç dağılımı) |

**v2 bulgu özeti:** 699 arama görevi (repo/code/commits/issues arama + fork ağ + owner + kullanıcı taraması) · ham havuz 7.634 → 2.791 doğrulanmış repo · 23 clientless · 265 cheat/injector · 342 client bot · 435 araç · 651 server/source · 1.075 diğer · GitHub dışı kaynaklar (M2Bob, LSBot, STMod, HLBot, HorusModus, PHANTOM Bot, KCABOT...) ayrı bölümde.

**Güç puanı (0-100):** kategori tabanı + yıldız/fork logaritması + güncellik + README/boyut/dil bütünlüğü + anahtar sinyal bonusları − fork/arşiv cezaları. Formülün tamamı v2 dosyalarında.

## 2) `research-checkpoints/` — Binary Teşhis Araştırması (önceki loop)

"CSingleton::Instance() NEVER DECLARED" binary teşhis kuralı, globalmetin derleme analizi, Astra2 lead'i vb. — checkpoint döngüsü ile üretilmiş bulgular.

## Loop Mühendisliği

Her loop turu `LOOP_LOG.md` içinde zaman damgası, API çağrı sayısı, neticeler ve sonraki görev listesi ile kayıtlıdır. Loop state dosyaları kalıcıdır; araştırma her an kesilip aynı noktadan sürdürülebilir.
