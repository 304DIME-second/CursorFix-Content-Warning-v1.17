# CursorFix-Content-Warning-v1.17
CursorFix restores keyboard and mouse input in Content Warning v1.17
# CursorFix for Content Warning

**English** | [Русский](#russian)

## English

This mod fixes the game freeze and invisible cursor issue in **Content Warning v1.17** caused by outdated mods referencing a removed class.

### The Problem
After the July 2024 update, the game removed `Zorro.Settings.BoolSetting`. Mods like **AlwaysPlayFinalDay** and **KeepCameraAfterDeath** still rely on it, causing a crash during settings loading. This breaks keyboard input and makes the cursor invisible – the game becomes unplayable.

### What This Mod Does
- Silences the crash in settings loading.
- Restores keyboard and mouse input.
- Makes the cursor visible again in menus and dialogs.
- Works without modifying broken mods or game files.

### Compatibility
- **Game:** Content Warning v1.17 and later (including pirated copies from online-fix.me)
- **Mod loader:** BepInEx 5.4.23+
- **Fixes mods:** Any mod referencing `BoolSetting` (e.g., AlwaysPlayFinalDay, KeepCameraAfterDeath)
- **Multiplayer:** Only host needs it, but recommended for all players.

### Installation
1. Install **BepInEx 5.4.23+** (if not already):
   - Download from [GitHub](https://github.com/BepInEx/BepInEx/releases)
   - Extract into game folder (next to `Content Warning.exe`)
   - Run the game once, then close it.

2. Download `CursorFix.dll` from [Releases](../../releases).

3. Copy the DLL into: Content Warning\BepInEx\plugins\
4. Launch the game. Done.

### Verification
After launching, check `BepInEx/LogOutput.log` for these lines:

[Info : CursorFix] CursorFix: loading...

[Info : CursorFix] CursorFix: patched SettingsHandler.RegisterPage

[Info : CursorFix] CursorFix: patched GlobalInputHandler.CanTakeInput

[Info : CursorFix] CursorFix: patched CursorHandler.Update

[Info : CursorFix] CursorFix: done!

You may still see warnings about mods – those are harmless.

### Important Notes
- Press any key after the main menu loads – input should work immediately.
- If you don't have the broken mods, this mod does nothing (safe to keep installed).

---

<a name="russian"></a>
## Русский

Этот мод исправляет зависание игры и невидимый курсор в **Content Warning v1.17**, вызванные устаревшими модами, ссылающимися на удалённый класс.

### Проблема
После обновления июля 2024 из игры удалили класс `Zorro.Settings.BoolSetting`. Моды вроде **AlwaysPlayFinalDay** и **KeepCameraAfterDeath** всё ещё используют его, что вызывает вылет при загрузке настроек. В результате не работает клавиатура, курсор не виден – игра становится неиграбельной.

### Что делает мод
- Убирает вылет при загрузке настроек.
- Восстанавливает ввод с клавиатуры и мыши.
- Делает курсор снова видимым в меню и диалогах.
- Работает без изменения сломанных модов или файлов игры.

### Совместимость
- **Игра:** Content Warning v1.17 и новее (включая пиратские копии с online-fix.me)
- **Загрузчик:** BepInEx 5.4.23+
- **Исправляет моды:** Любые, использующие `BoolSetting` (например, AlwaysPlayFinalDay, KeepCameraAfterDeath)
- **Мультиплеер:** Достаточно только хосту, но лучше всем.

### Установка
1. Установите **BepInEx 5.4.23+** (если ещё нет):
   - Скачайте с [GitHub](https://github.com/BepInEx/BepInEx/releases)
   - Распакуйте в папку с игрой (рядом с `Content Warning.exe`)
   - Запустите игру один раз, затем закройте.

2. Скачайте `CursorFix.dll` со [страницы релизов](../../releases).

3. Скопируйте DLL в папку: Content Warning\BepInEx\plugins\
4. Запустите игру. Готово.

### Проверка работы
После запуска откройте `BepInEx/LogOutput.log` – должны быть строки:

[Info : CursorFix] CursorFix: loading...

[Info : CursorFix] CursorFix: patched SettingsHandler.RegisterPage

[Info : CursorFix] CursorFix: patched GlobalInputHandler.CanTakeInput

[Info : CursorFix] CursorFix: patched CursorHandler.Update

[Info : CursorFix] CursorFix: done!

Предупреждения о сломанных модах всё ещё могут быть – это нормально.

### Важно
- После загрузки главного меню нажмите любую клавишу – ввод должен заработать сразу.
- Если у вас нет сломанных модов, мод ничего не меняет (можно оставить).
