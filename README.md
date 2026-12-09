<div align="center">

# GTA VI — Ukrainian Translation for PS5

**Unofficial Ukrainian localization of Grand Theft Auto VI for jailbroken PS5**<br>
**Неофіційна українська локалізація Grand Theft Auto VI для PS5 з jailbreak**

<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/brisoleg/GTA-VI-PS5-Ukrainian-Patch?label=Download&style=for-the-badge&color=0057B7" alt="Download the latest release" height="44"></a>

**[English](#english)** · **[Українською](#ukrainian)** · **[Releases](../../releases)** · **[Report a problem](../../issues)**

</div>

<a id="english"></a>

## English

### About

An independent Ukrainian translation of **Grand Theft Auto VI** for **jailbroken PS5** consoles. Menus, the map, missions, hints, messages and subtitles are translated: over 560,000 lines.

The translation is a payload (`.elf`) that replaces text in the memory of the running game. No game files are changed, so restarting the game brings everything back to the original.

> [!WARNING]
> **The translation was made with the help of AI and needs corrections.** Some lines have already been proofread and fixed by hand, but you will still find inaccuracies, awkward wording and untranslated places in the game. Every [bug report](../../issues) helps make the translation better with each release.

### Requirements

| | |
|---|---|
| Console | Jailbroken PS5 with an ELF loader on port **9021** (for example etaHEN or elfldr) |
| Game | **PPSA38500**, version **01.002.001**. Other versions are not supported: the payload checks the game and changes nothing if it does not match |
| Game language | English (recommended) |
| Disk space | about 35 MB in `/data/uapatch/` (the payload unpacks the translation data itself) |

### Installation

1. Download `GTA6-Ukrainian-vX.Y.Z.elf` from the [latest release](../../releases/latest).
2. **Start the game first** and wait for the main menu or gameplay.
3. Send the `.elf` to the console (port **9021**), for example from a PC or phone with [Hermes Link](https://github.com/Al-Azif/hermes-link/releases) or any other payload sender.
4. After a few seconds the notification **«Український переклад встановлено»** ("Ukrainian translation installed") appears. On the first run of a new version the payload also unpacks the translation data, which takes about a second.
5. Close and reopen any menu that was already on screen.

> [!IMPORTANT]
> - Send the payload **every time you start the game**: it only works until the game is closed.
> - The payload keeps running while the game runs. This is expected, do not close it.
> - Do not send the payload twice in one game session. If something went wrong, restart the game and send it again.

### In-game buttons

| Combo | What it does |
|---|---|
| **D-pad ↓ + R3** | turn the translation off / on |
| **D-pad ↓ + L3** | save the list of lines the game has just shown to `/data/uapatch/seen.tsv` (helps when reporting a problem) |

When the translation is turned off, menus and the map switch to English at once, subtitles from the next line. The game also receives the button presses.

### Uninstall

Just restart the game. To free the space, delete the `/data/uapatch/` folder on the console.

### Reporting a problem

Found wrong or untranslated text? [Open an issue](../../issues). Say where exactly it appeared and add a screenshot if you can.

If you press **D-pad ↓ + L3** while that text is on screen and attach `/data/uapatch/seen.tsv` and `/data/uapatch/uapatch.log` from the console, the line can be found and fixed much faster.

### Compatibility

- Tested only on game version **01.002.001**.
- Not tested together with other mods that change game text (other translations, VI-Patch). Do not run several translations at once.

### Credits

- The payload is built with [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) by John Törnblom.

<a id="ukrainian"></a>

## Українською

### Про проєкт

Незалежний переклад **Grand Theft Auto VI** українською для **PS5 з jailbreak**. Перекладено меню, мапу, завдання, підказки, повідомлення й субтитри — понад 560 000 рядків.

Переклад — це payload (`.elf`), який підміняє тексти в пам'яті запущеної гри. Файли гри не змінюються, тож після перезапуску гри все повертається як було.

> [!WARNING]
> **Переклад зроблено за допомогою штучного інтелекту і він потребує виправлень.** Частину рядків уже вичитано й виправлено вручну, але в грі ще трапляються неточності, невдалі формулювання й неперекладені місця. Будемо вдячні за кожне [повідомлення про помилку](../../issues) — так переклад з кожним випуском ставатиме кращим.

### Що потрібно

| | |
|---|---|
| Консоль | PS5 з jailbreak і завантажувачем ELF на порту **9021** (наприклад, etaHEN або elfldr) |
| Гра | **PPSA38500**, версія **01.002.001**. Інші версії не підтримуються: payload сам перевірить гру і нічого не змінить |
| Мова гри | англійська (рекомендовано) |
| Місце на диску | близько 35 МБ у `/data/uapatch/` (дані перекладу payload розпаковує сам) |

### Встановлення

1. Завантаж `GTA6-Ukrainian-vX.Y.Z.elf` з [останнього випуску](../../releases/latest).
2. **Спершу запусти гру** і дочекайся головного меню або самої гри.
3. Надішли `.elf` на консоль (порт **9021**) — наприклад, з ПК чи телефону через [Hermes Link](https://github.com/Al-Azif/hermes-link/releases) або будь-яку іншу програму для надсилання payload.
4. За кілька секунд з'явиться сповіщення **«Український переклад встановлено»**. Під час першого запуску нової версії payload ще розпаковує дані перекладу — це займає близько секунди.
5. Закрий і знову відкрий меню, яке вже було на екрані.

> [!IMPORTANT]
> - Payload треба надсилати **після кожного запуску гри**: він працює лише до її закриття.
> - Payload лишається запущеним, поки працює гра. Так і має бути, не закривай його.
> - Надсилати payload двічі за один запуск гри не можна. Якщо щось пішло не так — перезапусти гру й надішли ще раз.

### Кнопки в грі

| Комбінація | Що робить |
|---|---|
| **D-pad ↓ + R3** | вимкнути / увімкнути переклад |
| **D-pad ↓ + L3** | зберегти список рядків, які гра щойно показувала, у `/data/uapatch/seen.tsv` (допомагає описати помилку) |

Після вимкнення меню й мапа одразу переходять на англійську, а субтитри — з наступної репліки. Самі натискання гра теж отримує.

### Як видалити

Просто перезапусти гру. Щоб звільнити місце, видали теку `/data/uapatch/` на консолі.

### Повідомити про помилку

Знайшов неправильний або неперекладений текст — [відкрий issue](../../issues). Опиши, де саме він трапився, і за можливості додай знімок екрана.

Якщо вмикаєш **D-pad ↓ + L3**, коли цей текст на екрані, і прикладаєш файли `/data/uapatch/seen.tsv` та `/data/uapatch/uapatch.log` з консолі, рядок можна знайти й виправити набагато швидше.

### Сумісність

- Перевірено лише на версії гри **01.002.001**.
- Разом з іншими модами, що змінюють текст гри (інші переклади, VI-Patch), не перевірялося. Не запускай кілька перекладів одночасно.

### Подяки

- Payload зібрано за допомогою [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) від John Törnblom.

---

<div align="center">

<sub>This project is an independent and unofficial effort and is not affiliated with <b>Rockstar Games</b> or <b>Take-Two Interactive</b>.<br>All rights to the game and trademarks belong to their respective owners.</sub>

<sub>Цей проєкт є незалежним та неофіційним починанням і не пов'язаний з <b>Rockstar Games</b> або <b>Take-Two Interactive</b>.<br>Усі права на гру та торгові марки належать їхнім відповідним власникам.</sub>

</div>
