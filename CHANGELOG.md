# Changelog / История изменений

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