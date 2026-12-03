# Danger Thermal Universal — changelog


## v4.9.40-alpha
- 🇷🇺 Полностью переработан оверлей мониторинга (нативный рендер): исправлены обрезка при смене масштаба, лишняя зона нажатия под свёрнутыми кольцами и задержки отклика настроек.
- 🇷🇺 Обновлён fpsd (метрики GPU Bus / GMU).
- 🇬🇧 Reworked monitoring overlay (native renderer): fixed scale clipping, stray touch hitbox below collapsed rings, and settings lag.
- 🇬🇧 Updated fpsd (GPU Bus / GMU metrics).

## v4.9.38-alpha
- 🇷🇺 Улучшена производительность и отзывчивость WebUI.
- 🇷🇺 Улучшения и исправления работы оверлея мониторинга.
- 🇷🇺 Внутренние оптимизации и повышение стабильности модуля.
- 🇬🇧 Improved WebUI performance and responsiveness.
- 🇬🇧 Monitoring overlay improvements and fixes.
- 🇬🇧 Internal optimizations and overall stability improvements.

## v4.9.36-alpha
- 🇷🇺 Улучшена стабильность работы и подключения WebUI.
- 🇷🇺 Внутренние оптимизации и повышение надёжности модуля.
- 🇬🇧 Improved WebUI connection stability and reliability.
- 🇬🇧 Internal optimizations and overall module stability improvements.

## v4.9.35-alpha
- 🇷🇺 Нативный фикс сохранения PMIC в WebUI и webui_boot.sh: значение температуры PMIC теперь напрямую передаётся в автозагрузку при сохранении конфигурации.
- 🇬🇧 Native fix for PMIC limit persistence in WebUI and webui_boot.sh: PMIC temperature is directly passed into boot config on save.

## v4.9.34-alpha
- 🇷🇺 Исправлена запись и сохранение настроек PMIC в webui_boot.sh: введённые температуры теперь стабильно сохраняются в автозагрузку и применяются при старте системы без сброса на 95°C.
- 🇬🇧 Fixed PMIC temperature saving in webui_boot.sh: configured limits now persist cleanly into startup and apply on boot without falling back to 95°C.

## v4.9.33-alpha
- 🇷🇺 Обновления интерфейса (OTA) теперь приходят напрямую через GitHub — баннер «Доступно обновление интерфейса» снова работает там, где прежний канал был заблокирован.

## v4.9.32-alpha
- 🇷🇺 Переработан оверлей мониторинга: новый рендеринг HUD — масштаб и вид, корректное расположение и стабильный показ поверх игр.
- 🇷🇺 Исправлено чтение частоты DDR.

- 🇬🇧 Monitoring overlay reworked: new HUD rendering — scale and look , correct placement and stable display over games.
- 🇬🇧 Fixed DDR frequency reading.

## v4.9.31-alpha
- 🇷🇺 Полностью исправлен FPS-оверлей — монитор кадров снова работает стабильно.
- Добавлены две плитки быстрых настроек (FPS-оверлей и запись) — обе теперь регистрируются и появляются в шторке после перезагрузки.

- 🇬🇧 FPS overlay fully fixed — the frame monitor works reliably again.
- Added two quick-settings tiles (FPS overlay and recording) — both now register and show up in the quick panel after a reboot.

## v4.9.30-alpha
- Remove thermal files and set custom for u

- 🇷🇺 Как применить отключение thermal (замена файлов):
1. Прошей модуль в KernelSU/APatch/SukiSU, перезагрузись.
2. WebUI модуля → вкладка Thermal → панель монтирования.
3. «Сканировать» → отметь файлы (или «Рекомендованные») → «Применить».
4. Перезагрузка — заглушки монтируются поверх оригиналов (OverlayFS), thermal отключён.
⚠️ Не загрузилось за 90с → модуль сам отключится и перезагрузит.

🇬🇧 How to apply thermal disable (file replacement):
1. Flash the module in KernelSU/APatch/SukiSU, reboot.
2. Module WebUI → Thermal tab → mount panel.
3. "Scan" → check files (or "Recommended") → "Apply".
4. Reboot — stubs mount over originals (OverlayFS), thermal disabled.
⚠️ If it doesn't boot within 90s, the module auto-disables and reboots.

## v4.9.23-alpha
- Fix: after recent updates the WebUI could load blank and the AI-assistant chat and license/key activation would not bind — the info tiles showed only dashes, the device ID read "—", and temperature changes did not apply. This build restores the interface and re-syncs the module's internal integrity anchor, so the WebUI, the chat, key activation and thermal control all work again.
- No change to thermal, overlay or FPS behavior — those keep working.
- Installation stays limited to KernelSU / APatch / SukiSU. Reinstall this version and reboot once to apply.

## v4.9.21-alpha
- Fix: after updating to 4.9.20 the WebUI info tiles (version / CPU / GPU / RAM / temperature / CPU trip / ZRAM) could show only blank dashes — the previous package accidentally bundled an older interface core. The current interface is restored and the tiles read correctly again.
- Fix: startup performance tuning now runs from the boot service about 30 seconds after the system finishes booting, instead of during early boot — smoother, more reliable start.
- Installation stays limited to KernelSU / APatch / SukiSU.

## v4.9.20-alpha
- Internal cleanup: removed a leftover unused startup flag from the boot config; no change to thermal or overlay behavior
- Installation only on KernelSU / APatch / SukiSU — Magisk and Kitsune Mask are no longer supported

## v4.9.18-alpha
- Fix: the reboot fix shipped in 4.9.17 didn't fully take effect — the package still carried the old background-service binary, so after a reboot the FPS tile drew the overlay but only battery updated until you opened the WebUI once. The correct service binary (with the boot supervisor) is now bundled: tap the tile after a reboot and it counts FPS / frame time / GPU / DDR / NPU right away, no WebUI needed.
- Under the hood: moved to native Rust code, interface tidy-up, in-WebUI OTA updates, and a built-in statistics monitor.

## v4.9.17-alpha
- Fix: after a reboot, tapping the FPS-meter tile in the quick-settings shade now starts counting right away — you no longer have to open the WebUI first. The overlay's background service is brought up at boot instead of after the thermal setup finishes.

## v4.9.16-alpha
- New: built-in FPS / performance overlay (FPS, frame time, GPU/DDR/NPU load) — installs with the module, no separate app needed.
- The overlay and all thermal features are now completely free — no license key required.
- A license key is now needed only for the AI assistant chat.
- OTA updates are available to everyone.
- Overlay survives a reboot: the FPS service re-mounts debugfs and re-reads GPU memory on its own.
- Stability: bootloop self-recovery hardened, cleaner install, removed the diagnostic manifest file from the package.

## v4.8.9
- Fix: the license-key prompt was showing on every WebUI tab. It now appears only on the AI tab — thermal features keep working without a key.

## v4.8.8
- Fixed: after the 4.8.7 language update the WebUI AI chat froze on the "thinking…" indicator and never showed a reply. Resolved.
- The AI assistant still answers in your phone's system language.

## v4.8.7
- The WebUI now follows your phone's system language (full Russian / English interface).
- The AI assistant replies in your phone's system language.

## v4.8.6
- Copy button on every AI answer in the WebUI.
- Chat opens at the newest message (auto-scroll to bottom).
- AI assistant auto-reconnect — finds the server by itself, keeps working if the address changes.
- Anti-bootloop self-recovery: 3 failed boots in a row → the module auto-disables and saves a diagnostic log.
- Built-in WebUI AI assistant with per-device memory.
- Universal thermal throttling disable (Snapdragon).
