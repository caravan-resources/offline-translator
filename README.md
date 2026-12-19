# Офлайн-переводчик: обновления

Здесь лежат только обновления для приложения на телефоне, исходный код хранится отдельно.

- `update.json` — манифест. Приложение читает его при запуске и раз в 12 часов в фоне по Wi-Fi.
- `apk/` — APK приложения (файлы до 100 МБ можно хранить прямо в репозитории).
- Релизы GitHub — для больших файлов: новые версии моделей (например, NLLB, дообученный на правках, ~600 МБ).

Формат `update.json`:

```json
{
  "app": {"versionCode": 2, "versionName": "1.1", "url": "https://…/translator-1.1.apk", "sha256": "…", "notes": "что нового"},
  "models": [
    {"id": "nllb", "version": "2", "pack": "FILES", "url": "https://github.com/caravan-resources/offline-translator/releases/download/nllb-v2",
     "files": [{"name": "config.json", "sha256": "…"}, {"name": "shared_vocabulary.txt", "sha256": "…"},
               {"name": "sentencepiece.bpe.model", "sha256": "…"}, {"name": "model.bin", "sha256": "…"}],
     "notes": "дообучено на правках"}
  ]
}
```

Идентификаторы моделей: `nllb`, `asr_ru`, `asr_kk`, `asr_en`, `asr_zh`, `tts_ru`, `tts_kk_raya`, `tts_kk_issai`, `tts_en`.
Модель обновляется, только если она уже установлена на телефоне; прежняя версия остаётся для отката.
Новая версия приложения скачивается сама, установка — одним нажатием «Установить» (так требует Android).
