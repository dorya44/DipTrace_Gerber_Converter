# DipTrace Gerber Converter

Подготовка файлов Gerber и Excellon из экспорта DipTrace для передачи на производство плат.

[![Скачивания](https://img.shields.io/github/downloads/dorya44/DipTrace_Gerber_Converter/total?label=Скачивания)](https://github.com/dorya44/DipTrace_Gerber_Converter/releases)
[![Версия](https://img.shields.io/github/v/release/dorya44/DipTrace_Gerber_Converter?label=Версия)](https://github.com/dorya44/DipTrace_Gerber_Converter/releases/latest)

[**Скачать установщик 6.8.41 для Windows x64**](https://github.com/dorya44/DipTrace_Gerber_Converter/releases/download/v6.8.41/DipTrace_Gerber_Converter_6_8_41_Setup.exe)

## Возможности

- Распознавание и ручное назначение слоёв, предварительная проверка комплекта.
- Экспорт в ZIP или отдельные файлы, профили именования фабрик.
- Просмотр 2D и 3D OpenGL, измерения, сетка с ручным шагом и экспорт PNG.
- Русский, украинский и английский интерфейс.
- История последних проектов в профиле пользователя.

## Скриншоты

### Конвертация

![Окно конвертации](conversion.png)

### Просмотр 2D

![Просмотр платы в 2D](preview-2d.png)

### Просмотр 3D

![Просмотр платы в 3D](preview-3d.png)

На скриншотах показана демонстрационная плата.

## Установка

1. Скачайте установщик из [последнего релиза](https://github.com/dorya44/DipTrace_Gerber_Converter/releases/latest).
2. Запустите его и следуйте указаниям мастера.
3. Выберите папку с файлами Gerber и сверловки в программе.

Установщик 6.8.41 пока не имеет цифровой подписи. SHA-256:

`e5c97f6a6ee6d02821dd6108e24fc2610dd6e5e9be9043b2d9f2b4897bb82e24`

## Перед отправкой на производство

Проверьте назначение слоёв, Gerber и сверловку в независимом просмотрщике и сверьте требования выбранной фабрики. Встроенная проверка не гарантирует пригодность файлов для производства.

Программа является независимым инструментом и не относится к официальным продуктам DipTrace.
