# Anima Ma — official binary releases

This repository hosts the official binary releases and SHA-256 checksums for **Anima Ma**. No source code is published here — only release artifacts.

- Project page: https://asuvi.net/anima-ma/
- Web demo: https://asuvi.net/anima-ma/demo/
- Releases: https://github.com/Asuvi/anima-ma/releases

Each release attaches `anima-ma-windows.zip` (Windows), `anima-ma-android.apk` (Android), `SHA256SUMS.txt` and `release.json`. Download the files from the [Releases page](https://github.com/Asuvi/anima-ma/releases).

## Verify a download (SHA-256)

Windows (PowerShell):

```powershell
Get-FileHash .\anima-ma-windows.zip -Algorithm SHA256
Get-FileHash .\anima-ma-android.apk -Algorithm SHA256
```

Linux / macOS / Android (bash):

```bash
sha256sum anima-ma-windows.zip anima-ma-android.apk
# or verify against the attached sums file:
sha256sum -c SHA256SUMS.txt
```

Compare the result with the hashes in `SHA256SUMS.txt` (also on the project page under "SHA-256 checksums").

---

# Anima Ma — официальные бинарные релизы

Этот репозиторий содержит официальные бинарные релизы и контрольные суммы SHA-256 для **Anima Ma**. Исходный код здесь не публикуется — только артефакты релизов.

- Страница проекта: https://asuvi.net/anima-ma/
- Веб-демо: https://asuvi.net/anima-ma/demo/
- Релизы: https://github.com/Asuvi/anima-ma/releases

В каждом релизе: `anima-ma-windows.zip` (Windows), `anima-ma-android.apk` (Android), `SHA256SUMS.txt` и `release.json`. Скачивайте файлы со [страницы релизов](https://github.com/Asuvi/anima-ma/releases).

## Проверка скачанного файла (SHA-256)

Windows (PowerShell):

```powershell
Get-FileHash .\anima-ma-windows.zip -Algorithm SHA256
Get-FileHash .\anima-ma-android.apk -Algorithm SHA256
```

Linux / macOS / Android (bash):

```bash
sha256sum anima-ma-windows.zip anima-ma-android.apk
# или сверить с приложенным файлом сумм:
sha256sum -c SHA256SUMS.txt
```

Сверьте результат с хэшами из `SHA256SUMS.txt` (также на странице проекта, блок «Контрольные суммы SHA-256»).