# NavShield SDK v2.7

Антифрод геолокации и защита одометра от РЭБ для Android-приложений (логистика, доставка, SFA/мерчандайзинг, выездной сервис).

## Ключевые характеристики

- **Android AAR (`navshield-sdk-release.aar`):** 0.95 МБ, 0 нативных `.so`, чистый Kotlin (без ONNX Runtime, TensorFlow Lite и GMS).
- **Детект скрытой подмены (`isMock = false`):** анализ IMU + GNSS C/N0 и `GnssMeasurements`, Wi-Fi overlap, стабильности соты и шагомера.
- **Защита честных пользователей под РЭБ:** отделяет городское глушение GPS и тоннели от синтетической подмены маршрута.
- **Криптографическая проверка на сервере (`SignedTelemetryEnvelope`):** цепочка `SHA-256` по 1 Гц признакам + `HMAC-SHA256` + одноразовый `nonce` без передачи сырых `lat`/`lon` координат.

## Интерактивное демо

- Открыть стенд в браузере: https://JackShepetilov.github.io/navshield/

## Проверка на реальном Android-устройстве

- Benchmark APK: https://github.com/JackShepetilov/navshield/releases/tag/v2.7

## Пилот (14 дней в режиме логирования)

- Telegram: https://t.me/tony_jarko (`@tony_jarko`)
- Email: mattew.q@yandex.ru
