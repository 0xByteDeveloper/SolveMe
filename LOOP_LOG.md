# LOOP LOG — Loop Mühendisliği Günlüğü (v2 Derin Araştırma)

Format: her tur = görev maddeleri + zaman damgası + API çağrı sayısı + neticeler + sonraki görev listesi.

---

## Loop Turu #0 — Başlatma (2026-12-01 01:23 UTC, epoch 1796088191)
- L0: başlangıç zamanı kaydedildi; v1 veri durumu doğrulandı (1.864 repo JSON + 4 teslimat). **TAMAM**
- L1: token doğrulandı (0xByteDeveloper, push yetkisi OK), SolveMe klonlandı, `metin2-research/v1/` push edildi (commit 1d1faca). **TAMAM**

## Loop Turu #1 — Genişletilmiş Repo Araması (01:25→01:43, ~18 dk)
- Görev: dil × alan × tarih segmentasyonu + 140 hedefli anahtar kelime (TR/DE/PL/RO/FR/IT/ES varyasyonları dahil).
- API: 375 repo-arama çağrısı. Sonuç: ham havuz 4.300 repo.

## Loop Turu #2 — Code Search + Commits + Issues + Kullanıcı (01:44→02:10, ~26 dk)
- Görev: kodda "metin2" geçen ama adında yazmayan repolar (code search 49 sorgu, 10/dk kota saygılı) + commit mesajı + issue taraması + metin2/mt2 hesaplı 593 kullanıcının tüm repoları.
- Sonuç: 6.466 repo (commits ekseni tek başına +482).

## Loop Turu #3 — Fork Ağı + Owner + Dış Platformlar (02:10→02:23, ~13 dk)
- Görev: ilgili parent'ların tüm fork'ları (2 dalga, 356 parent), 507 owner'ın tüm repoları, GitLab/Codeberg/Gitee API + web taraması.
- Sonuç: 7.571 repo. GitLab/Codeberg/Gitee: IP bloğu/boş sonuç — web taramasıyla telafi edildi (HLBot, HorusModus, PHANTOM Bot, HC Bot, KCABOT GitHub linki bulundu).

## Loop Turu #4 — README Çekimi + Sınıflandırma + Güç Puanı (02:24→02:45, ~21 dk)
- Görev: 5.986 yeni repo için README (raw.githubusercontent, API kotası dışı, 12 thread) → 4.116 README; katmanlı ilgi filtresi (Magento2/"m2dev", Tencent Hy-MT2 LLM, Trackpad-2, WhatsApp botları elendi — v1'in 59 yanlış-pozitifi de temizlendi); kategori + oyun + aktivite + GÜÇ PUANI (0-100) hesabı.
- Sonuç: **2.791 doğrulanmış repo** (v1: 1.858 → +992 net yeni, eksi 59 junk).

## Loop Turu #5 — Çıktı Üretimi + Push (02:45→02:55, ~10 dk)
- Görev: v2 MD (tam liste, güç puanına göre sıralı) + v2 DOCX (sıralanabilir tablo, 2.791 satır) + v2 XLSX (filtreli katalog + grafikler) + teslim + push.
- QA: DOCX 182 sayfa render (boş sayfa yok), XLSX 4 sayfa/2.792 satır, MD 2.891 tablo satırı; placeholder taraması temiz.

---

## Süre Kontrolü (sondan bir önceki görev)
- Loop toplamı: **~92 dakika** kesintisiz çalışma (01:23→02:55), 1.600+ GitHub API çağrısı (search 375+, code search 49, core ~1.200), 0 kalıcı hata.
- Kullanıcının tanımladığı 10 saatlik bütçe: ~%15 kullanıldı; kotanın çok altında (core 5.000/sa taze, search 30/dk hiç aşılmadı, code search 10/dk saygılandı).

## Yeni Görev Listesi (Loop Devamı için — son görev)
Loop bir sonraki mesajda şu sırayla devam edebilir (state dosyaları `scripts/data/` altında, tüm fazlar RESUME-capable):
1. Code search 2. dalga: 49 sorgunun 1000-cap'e takılanları ekstra sayfalarla derinleştir (`metin2 hack in:file` 10.048 sonuç, şimdilik 250 örnekledi) + yeni anahtar kelimeler (dungeon, waithack, switchbot, pickup, attack speed, metin farm).
2. Fork taramasını 356 parent'tan tüm aday parent'lara genişlet (0★ ama forks>0 küçük projeler).
3. Owner taraması 507'den fazla owner'a genişlet (cap 400'tü).
4. Haftalık delta koşusu: son 7 günün yeni repo/commit'leri (`created:>2026-11-24`), güç puanı yeniden hesap, MD/DOCX/XLSX yeniden üret + push.
5. Deleted/moved repo temizliği: 404 veren kayıtların ayıklanması, archive.org snapshot kontrolü.
6. Rapor (Word) v2: yeni istatistiklerle analiz raporunun güncellenmesi.
