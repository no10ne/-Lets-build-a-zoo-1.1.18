# -Lets-build-a-zoo-1.1.18
Let's Build a Zoo — Русский перевод для v1.1.18 (build 27401328)  Полный русский перевод интерфейса и текста (8 143 записи) с читаемым шрифтом Segoe UI. Адаптация русификатора STEANDR под актуальную версию игры: исправлен вылет при запуске, вызванный несовместимостью старого DLL с новым движком v1.1.18. Все обновления игры и сохранения сохранены.

Что сделал 
1. Причина вылета: архив STEANDR от 06.11.2026 собран под старый SEngineCore (v1.1.16); в актуальной игре v1.1.18 / build 27401328 изменилось 10 вызовов движка → MissingMethodException: SEngine.Reader.DoesFileExist(String, String).
2. Вместо старого DLL целиком (в нём нет обновления Amphibian и др.) перенес в официальный DLL 1.1.18 только правки перевода:
   - LanguageInformation.GetSupportedLanguages() → добавлен Language.Russian;
   - LoadFontSet.AddFonts() → вызов нового AddReadableRussian() и 7 добавленных классов RussianReadable* (по 66 глифов, метрики из пакета STEANDR, адаптированы под новую сигнатуру SpringFontCharacter с TextureFileName и FontBase.startEndIndices).
3. Проверка: игра запускается, новых краш-дампов нет, игровой контент и сохранения (Save Version 199) не затронуты.

Установка: скопировать LetsBuildAZoo.dll с заменой в папку игры, папку Content слить с существующей (не удалять), в настройках языка выбрать «Русский» (после Italiano) → Confirm. После проверки целостности Steam DLL нужно скопировать повторно.

Автор: 
Автор перевода: STEANDR · Адаптация под v1.1.18: точечная правка IL.
https://github.com/STEANDR/lets-build-a-zoo-russian?tab=readme-ov-file
