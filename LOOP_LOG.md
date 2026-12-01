# LOOP LOG — Loop Mühendisliği Günlüğü (v2 Derin Araştırma)

Format: her tur = görev maddesi listesi + zaman damgası + API çağrı/harcanan kota + neticeler + sonraki görev listesi.

---

## Loop Turu #0 — Başlatma
- **Başlangıç zamanı:** 2026-12-01 01:23 UTC (epoch 1796088191)
- **API bütçesi:** kullanıcı tanımı "min 10 saat" — search 30/dk, core 5.000/sa, code search 10/dk sınırlarına saygılı çalış.
- **Görev maddeleri (loop'a girişte):**
  1. L0: başlangıç zamanını kaydet, önceki veri durumunu doğrula — **TAMAM** (1.864 repo JSON veritabanı + 4 teslimat dosyası sağlam)
  2. L1: token + SolveMe deposunu doğrula, v1 dosyalarını push et — **TAMAM** (token: 0xByteDeveloper, push izni var; repo klonlandı, `metin2-research/v1/` eklendi)
  3. L2: genişletilmiş repo araması (dil × anahtar kelime × alan varyasyonları)
  4. L3: code search + commits/issues araması
  5. L4: fork ağ taraması
  6. L5: owner + topic/user taraması
  7. L6: GitHub dışı tarama (GitLab, Codeberg, web)
  8. L7: README çekimi + kategorizasyon + oyun adı tespiti
  9. L8: güç puanı hesabı (0-100), eski 1.858 + yeni bulgular tek havuzda
  10. L9: v2 MD tam listesi (oyun adı, repo, açıklama, son güncelleme, güç puanı)
  11. L10: v2 DOCX sıralanabilir tablo
  12. L11: süre kontrolü, final push, yeni görev listesi (loop devamı)
- **Notlar:** depoda `research-checkpoints/` (önceki binary teşhis loop'u) var — korunur, dokunulmaz.

(sonraki turlar aşağıya eklenecek)
