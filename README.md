# Шифратор / Дешифратор RSA и LSB

Десктопное приложение для шифрования текста алгоритмом RSA и скрытия сообщений в изображениях (LSB). Разработано как школьный проект для изучения асимметричного шифрования и стеганографии без сторонних криптобиблиотек.

## Возможности

- **RSA (шифрование и дешифрование):** генерация 1024-битных простых чисел (Миллер — Рабин), расчет закрытого ключа (расширенный алгоритм Евклида), поддержка пользовательских ключей (`e` и `n`).
- **LSB-стеганография:** сокрытие UTF-8 текста в битах RGB-пикселей с 32-битным заголовком длины; работа в оперативной памяти с выводом в lossless `PNG`.

## Стек технологий

- Python 3, Flask, Pillow, PyWebView, PyInstaller.

## Быстрый старт

```bash
git clone https://github.com/oohoggh/RSA-LSB-Cipher
cd rsa-lsb-cipher
pip install flask pillow pywebview
python app.py
```

## Сборка `.exe` (Windows)

```bash
pip install pyinstaller
pyinstaller --noconsole --onefile --icon="static/icon.ico" --add-data "templates;templates" --add-data "static;static" --name "RSA-LSB-Cipher" app.py
```

## Важно помнить

Используйте только форматы без сжатия (`PNG`, `BMP`). Сжатие в `JPEG` через мессенджеры разрушит скрытые данные.
