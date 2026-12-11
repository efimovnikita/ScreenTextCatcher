# 01: Общий сервис открытия папки скриншотов и корректная обработка ошибок на дэшборде

**What to build:** Выделить проверку, автоматическое создание (при отсутствии) и открытие папки скриншотов в Проводнике в единую тестируемую операцию `IScreenshotService.OpenScreenshotFolder`, перевести на неё существующую кнопку открытия папки скриншотов на дэшборде и исправить обработку ошибок на дэшборде (запись в Serilog и отдельный локализованный заголовок ошибки вместо «Ошибка сохранения скриншота»).

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] `IScreenshotService` и `ScreenshotService` предоставляют метод `OpenScreenshotFolder(string folderPath)` с опциональным внедряемым делегатом запуска папки (`Action<string>? folderLauncher`), по умолчанию открывающим папку в Проводнике через `Process.Start` (`UseShellExecute = true`).
- [ ] `OpenScreenshotFolder` валидирует непустой путь (`ArgumentException`), создаёт каталог при его отсутствии и передаёт путь в `folderLauncher`, пробрасывая исключения наружу без проглатывания.
- [ ] В `LocalizationManager` добавлен ключ `Loc_NotificationOpenFolderErrorTitle` для обоих языков (`ru`: «Ошибка открытия папки скриншотов», `en`: «Failed to Open Screenshots Folder»).
- [ ] Кнопка открытия папки скриншотов на дэшборде использует общий метод, делегирующий в `IScreenshotService.OpenScreenshotFolder`, логирует исключения в Serilog и показывает диалог ошибки с заголовком `Loc_NotificationOpenFolderErrorTitle`.
- [ ] Модульные тесты подтверждают создание отсутствующей папки, открытие существующей папки, валидацию пустого пути, проброс исключений launcher'а и наличие `Loc_NotificationOpenFolderErrorTitle` в обоих языках; `dotnet test` и `dotnet build` проходят без ошибок.
