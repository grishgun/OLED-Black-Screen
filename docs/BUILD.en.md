# Building OLED Black Screen — English

[Русский](BUILD.ru.md) | **English**

## Prerequisites

- Windows 11 x64 build environment.
- Visual Studio Build Tools with **MSVC v143 or newer** and a **Windows SDK**.
- An **x64 Native Tools Command Prompt for Visual Studio**.

## Compile

In the repository directory:

```cmd
Build-Windows.cmd
```

The script compiles `OledBlackScreen.c`, compiles `OledBlackScreen.rc` (embedding `icon.ico`), and links `OledBlackScreen.exe` for Windows x64.

The program uses standard Windows DLL imports and statically links the MSVC C runtime (`/MT`); no separate VC runtime installation is needed.

## CI / publishing a release

The workflow is at `.github/workflows/release.yml`:

- Every push to `main` builds the app and uploads `OLED-Black-Screen-Windows-x64` under the **Actions** run.
- Update `VERSION` to a new `vX.Y.Z` value and push the changes to `main`. After a successful build, Actions creates the corresponding public release if it does not exist.
- The release contains `OledBlackScreen.exe`, `OLED-Black-Screen-Windows-x64.zip`, and `SHA256SUMS.txt`. Existing releases are not overwritten. GitHub Actions needs `contents: write`.

Do not describe a CI build as a tested release: compiling successfully does not prove correctness at runtime.

## Sanity-check checklist (Windows)

1. Launch the app; verify the tray icon appears and the process consumes negligible CPU when idle.
2. Toggle autostart and verify it works after signing in again.
3. Invoke **Black screen** from the tray, the classic desktop context menu, and Ctrl+F11 while another app has focus. Hold F11 to check that auto-repeat does not immediately dismiss the overlay.
4. Verify true black on every attached monitor, with HDR enabled and disabled if applicable.
5. Verify pointer movement alone does not dismiss, but a key, button or wheel does.
6. Check that keyboard and mouse work normally after closing the overlay.
7. Exit and verify that the tray icon and desktop menu item disappear.
8. Test recovery after Explorer restarts and after changing display configuration.
9. With a paused game, test Ctrl+F11 in borderless and exclusive fullscreen separately; verify black coverage, unchanged foreground focus where supported, dismissal, and normal input afterward.

The project cannot guarantee behavior under elevated secure desktops, lock screens, exclusive full-screen apps, Remote Desktop, or multiple conflicting overlays.