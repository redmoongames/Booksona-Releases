# Booksona

Читайте книги и слушайте их по ролям на Mac. Booksona сохраняет закладки, переводы, записи и место чтения на компьютере. Интерфейс доступен на русском и английском языках.

**[Скачать для macOS](https://github.com/redmoongames/Booksona-Releases/releases/latest)** · [Все версии](https://github.com/redmoongames/Booksona-Releases/releases) · [itch.io](https://redmoonthebest.itch.io/booksona)

## Установка

1. На Mac с Apple Silicon и macOS 14 или новее скачайте архив с окончанием `macOS-arm64-Direct.zip` в разделе **Assets**.
2. Распакуйте архив. Закройте предыдущую версию Booksona и перенесите Booksona.app в **Applications**.
3. Откройте приложение, выберите язык и попробуйте встроенный рассказ или добавьте свою книгу.

Для чтения модели не нужны. Для озвучки по ролям отдельно установите oMLX 0.8.5 в Applications и выберите VoxCPM2 или MOSS в настройках моделей. Для перевода и автоматического разбора глав нужен Qwen4. Модели и среда исполнения в дистрибутив не входят.

Direct хранит книги в `~/Documents/Booksona`. Перед обновлением сделайте резервную копию этой папки. При переходе из Mac App Store сохраните прежнюю библиотеку и импортируйте исходные файлы в Direct. Закладки и позиция из песочницы магазина автоматически не переносятся.

## About this release channel

Booksona is a local ebook reader for Apple Silicon Macs running macOS 14 or later. Download the Direct ZIP under **Assets**, unzip it and move Booksona.app to **Applications**. Reading works without AI models. Speech and translation require separate local models and runtimes.

This repository hosts public downloads and documentation. Booksona is closed source. GitHub’s automatic source archives contain the files in this repository. For the corresponding Qt sources, notices and replacement instructions, download `Booksona-Qt-6.9.3-Sources.zip` from the release. Booksona uses shared Qt 6.9.3 libraries under LGPLv3. Built with Fish Audio.
