<div align="center">

<img src="assets/banner.png" alt="AI SpellChecker — проверка текста нейросетью" width="100%">

<br>

[![Скачать установщик](https://img.shields.io/badge/Скачать-установщик-22c55e?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mr-muriel/AISpellChecker/releases/latest/download/AISpellChecker-Setup.exe)
&nbsp;
[![Скачать portable](https://img.shields.io/badge/Скачать-portable-1f2937?style=for-the-badge&logo=files&logoColor=white)](https://github.com/mr-muriel/AISpellChecker/releases/latest/download/AISpellChecker-Portable.zip)

[![Версия](https://img.shields.io/github/v/release/mr-muriel/AISpellChecker?color=22c55e&label=версия)](https://github.com/mr-muriel/AISpellChecker/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?logo=windows)
![.NET](https://img.shields.io/badge/.NET%20Framework-4.8-512bd4)
[![Загрузки](https://img.shields.io/github/downloads/mr-muriel/AISpellChecker/total?color=22c55e&label=загрузки)](https://github.com/mr-muriel/AISpellChecker/releases)

**Выделили текст — нажали сочетание — текст без ошибок.**
Работает в мессенджерах, браузере, почте, документах и играх. Исправляет ошибки и не переписывает ваши слова.

</div>

---

## Возможности

<table>
<tr>
<td width="50%" valign="top">

### ✍️ Только ошибки — слова ваши
Орфография, пунктуация, заглавные буквы и опечатки. Тон, стиль и формулировки остаются как были, а обращение на «Вы» не превращается в «вы».

### ⌨️ В любой программе
Выделите текст и нажмите <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd>. В окне видно, что было и что стало. <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Enter</kbd> вставляет исправленный текст на место выделенного.

### 🆓 Работает и без ключа
Без нейросети текст проверяют Яндекс.Спеллер и LanguageTool. Ключ API добавляет запятые, согласование и сложные случаи.

</td>
<td width="50%" valign="top">

### 🤖 Любая нейросеть
NVIDIA, DeepSeek, Mistral, Claude, OpenAI, OpenRouter или свой сервер с OpenAI-совместимым API. Кнопка «Проверить подключение» сразу покажет, всё ли настроено.

### 🔐 Ключ под защитой
Ключ хранится зашифрованным средствами Windows (DPAPI) и отправляется только выбранному сервису. Нейросеть получает только выделенный текст.

### 🎨 Своё оформление
13 тем, 8 стилей окна, десятки шрифтов, акцентный цвет, своё название и значок программы. Всё меняется сразу, без перезапуска.

</td>
</tr>
</table>

## Скриншоты

<div align="center">
<img src="assets/screenshots/result.png" width="48%" alt="Окно результата">
&nbsp;
<img src="assets/screenshots/result-light.png" width="48%" alt="Окно результата, светлая тема">
</div>

<br>

<img src="assets/screenshots/main.png" width="100%" alt="Главное окно">

<details>
<summary><b>Ещё оформления</b> — «Мята», правое меню, «брутализм»</summary>
<br>

<img src="assets/screenshots/mint.png" width="100%" alt="Тема «Мята»">
<img src="assets/screenshots/design.png" width="100%" alt="Раздел «Оформление»">
<img src="assets/screenshots/brutal.png" width="100%" alt="Стиль «Брутализм»">

</details>

## Установка

| | Установщик | Portable |
|---|---|---|
| **Файл** | [`AISpellChecker-Setup.exe`](https://github.com/mr-muriel/AISpellChecker/releases/latest/download/AISpellChecker-Setup.exe) | [`AISpellChecker-Portable.zip`](https://github.com/mr-muriel/AISpellChecker/releases/latest/download/AISpellChecker-Portable.zip) |
| **Права администратора** | не нужны | не нужны |
| **Где хранятся данные** | `%AppData%\AISpellChecker` | папка `Data` рядом с программой |
| **Ярлыки и автозапуск** | ✅ создаёт сам | включается в настройках |
| **Удаление** | «Приложения» в Windows или ярлык удаления | удалить папку |

**Установщик.** Запустите `AISpellChecker-Setup.exe`, выберите папку и ярлыки, нажмите «Установить». Новая версия ставится поверх старой, настройки сохраняются.

**Portable.** Распакуйте архив в любую папку, например на флешку, и запустите `AISpellChecker.exe`. Файл `portable.txt` рядом с программой включает портативный режим. Если его удалить, данные будут храниться в профиле Windows.

> [!NOTE]
> Windows SmartScreen может предупредить о неизвестном издателе, потому что программа не подписана сертификатом. Нажмите «Подробнее» → «Выполнить в любом случае».

## Подключение нейросети

1. Откройте программу и перейдите в «Проверка текста» → «Нейросеть».
2. Выберите сервис. Кнопка «Получить ключ» откроет страницу, где его можно создать.
3. Вставьте ключ, при желании выберите модель и нажмите «Проверить подключение».

Без ключа всё тоже работает: проверка идёт через Яндекс.Спеллер.

## Горячие клавиши

| Действие | По умолчанию |
|---|---|
| Проверить выделенный текст | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> |
| Вставить исправленный текст | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Enter</kbd> |
| Закрыть окно результата | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>X</kbd> или <kbd>Esc</kbd> |

Любое сочетание можно изменить в разделе «Проверка текста».

## Вопросы

<details>
<summary><b>Нейросеть перепишет мой текст «по-своему»?</b></summary>

Нет. AI SpellChecker исправляет только ошибки: орфографию, пунктуацию, регистр и опечатки. Если хотите другие правила, промт для нейросети можно отредактировать в разделе «Промт для ИИ».
</details>

<details>
<summary><b>Куда отправляется текст?</b></summary>

Только выделенный фрагмент и только в выбранный сервис: нейросеть по вашему ключу или Яндекс.Спеллер / LanguageTool. История проверок не сохраняется и никуда больше не отправляется.
</details>

<details>
<summary><b>Сочетание не срабатывает</b></summary>

Возможно, его заняла другая программа. При запуске AI SpellChecker предупредит об этом. Задайте другое сочетание в разделе «Проверка текста».
</details>

## Требования

- Windows 10 или 11 (x64 / x86)
- .NET Framework 4.8 — уже встроен в Windows 10 (версия 1903 и новее) и Windows 11
- Интернет — для проверки текста

---

<div align="center">
<sub>Другие программы автора: <a href="https://github.com/mr-muriel/MultiClipboard">MultiClipboard</a> — история буфера обмена · <a href="https://github.com/mr-muriel/AutoCopy">AutoCopy</a> — копирование без Ctrl+C</sub>
</div>
