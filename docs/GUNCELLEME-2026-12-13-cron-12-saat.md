# Workflow cron sıklığı 12 saate çıkarıldı (2026-12-13)

## Neden
Supabase free plan egress limiti aşıldı (9,13 GB / 5 GB). Her sync backend'de eşleşme adaylarını ve sağlayıcı
kayıtlarını DB'den çekiyor; günde ~25 sync egress'in ana kaynağıydı. Kullanıcı kararı: tüm kaynaklar 12 saatte bir.

## Değişen dosyalar (yalnızca `schedule.cron` satırı)
- `.github/workflows/biletcom.yml`: `45 */6 * * *` -> `45 */12 * * *`
- `.github/workflows/biletimgo.yml`: `30 */6 * * *` -> `30 */12 * * *`
- `.github/workflows/biletinial.yml`: `15 */6 * * *` -> `15 */12 * * *`
- `.github/workflows/ticketmaster.yml`: `10 */6 * * *` -> `10 */12 * * *`
- `.github/workflows/municipal.yml`: `30 */4 * * *` -> `30 */12 * * *`

## Etki
- Etkinlik verisi en fazla ~12 saat gecikmeli güncellenir (eskiden 4-6 saat). Günlük sync sayısı yaklaşık yarıdan azına düşer.
- Dakika ofsetleri korundu; kaynaklar aynı saatte çakışmaz. Çalışma saatleri UTC 00:xx ve 12:xx.

## Bilerek dokunulmayanlar
- `serpapi.yml`, `trends.yml`, `merge.yml` (cron'u yok / farklı amaç), secret adları, `permissions`, tetikleme zinciri.

## Test
Çalıştırılmadı (yalnızca zamanlama satırı; GitHub Actions'ta canlı doğrulanır). Elle tetiklemek için `workflow_dispatch` varsa kullanılabilir.
