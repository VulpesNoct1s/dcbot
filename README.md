# dcbot

Discord.js (v14) ile yazılmış, slash komutları destekleyen moderasyon ve eğlence botu.

## Özellikler

- **Moderasyon:** `ban`, `kick`, `sil` (mesaj silme)
- **Eğlence:** `trivia` (bilgi yarışması)
- **Yardımcı:** `ping`, `uptime`
- Winston ile loglama (konsol + `bot.log`)

## Kurulum

1. Bağımlılıkları yükle:
   ```bash
   bun install
   ```
2. `.env.example` dosyasını `.env` olarak kopyala ve değerleri doldur:
   ```env
   DISCORD_TOKEN=bot_tokenin
   CLIENT_ID=uygulama_id
   GUILD_ID=sunucu_id
   ```
3. Botu çalıştır:
   ```bash
   bun run index.js
   ```

Açılışta slash komutları `GUILD_ID` ile belirtilen sunucuya kaydedilir.

> **Güvenlik:** `.env` dosyasını asla commit etme. Token'ı paylaştıysan Discord Developer Portal'dan yenile.
