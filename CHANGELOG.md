# Changelog / История изменений

## v0.2.2 — focus-preserving overlay / сохранение фокуса

**English**
- Show the overlay using WS_EX_NOACTIVATE and SWP_NOACTIVATE; no forced foreground or keyboard focus.
- Prevent mouse activation of the overlay.
- Improve compatibility with borderless games; exclusive fullscreen coverage and focus preservation are not guaranteed.
- Hotkey, input dismissal, logo and autostart unchanged. Interactive game testing pending.

**Русский**
- Чёрное окно отображается без принудительного захвата фокуса (WS_EX_NOACTIVATE, SWP_NOACTIVATE).
- Предотвращена активация окна мышью.
- Улучшение совместимости с безрамочными играми; перекрытие эксклюзивного Fullscreen и сохранение фокуса не гарантируются.
- Хоткей, выход по вводу, логотип и автозапуск сохранены. Проверка в играх ещё предстоит.

## v0.2.1 — eclipse logo / новый логотип «Затмение»

**English**
- New eclipse branding in the Windows executable, system tray, desktop context menu, GitHub documentation and release page.
- Multi-resolution icon (16, 24, 32, 48, 64, 128 and 256 px).
- Functionality and Ctrl+F11 hotkey unchanged.

**Русский**
- Новый логотип «Затмение» в EXE, системном трее, контекстном меню рабочего стола, документации GitHub и на странице релиза.
- Иконка в семи размерах: 16, 24, 32, 48, 64, 128 и 256 пикселей.
- Функционал и горячая клавиша Ctrl+F11 не изменены.

## v0.2.0 — global hotkey / глобальная горячая клавиша

**English**
- Global Ctrl+F11 activation using Win32 RegisterHotKey; no idle keyboard hooks or polling.
- Prevent held activation key repeats and debounce rapid reactivation after dismissal.
- Show hotkey availability in the tray menu.
- Add prominent download links, portable ZIP and versioned public releases.
- Interactive Windows testing pending.

**Русский**
- Глобальное включение по Ctrl+F11 через Win32 RegisterHotKey без постоянных перехватчиков и опроса.
- Защита от автоповтора клавиши и мгновенного повторного включения после выхода.
- Отображение доступности сочетания в трее.
- Заметные ссылки на скачивание, ZIP и версионные публичные релизы.
- Интерактивная проверка в Windows ещё не проведена.

## v0.1.0-preview — initial preview / первая предварительная версия

**English**
- Native Windows x64 tray application.
- Black fullscreen overlay covering the virtual desktop.
- Exit on keyboard, mouse button or wheel; ignore pointer movement.
- Classic desktop context menu command, optional launch at startup.
- Source code, build script, icon, MIT license, CI build and preview release workflow.
- Runtime testing on Windows: **pending**.

**Русский**
- Нативная программа для Windows x64 со значком в трее.
- Чёрный полноэкранный оверлей на весь виртуальный рабочий стол.
- Выход по клавиатуре, кнопке мыши или прокрутке; движение указателя игнорируется.
- Пункт классического контекстного меню рабочего стола, необязательный автозапуск.
- Исходники, скрипт сборки, иконка, лицензия MIT и GitHub Actions.
- Проверка работы в настоящем сеансе Windows: **ещё не проведена**.