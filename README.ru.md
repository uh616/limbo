<div align="center">

<img src="assets/hero-banner.png" alt="LIMBO — Монохромная тактическая консоль для Diablo IV" width="100%" />

<br />
<br />

[![Release](https://img.shields.io/github/v/release/uh616/limbo?style=for-the-badge&color=f4f4f5&labelColor=09090b&label=RELEASE)](https://github.com/uh616/limbo/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/uh616/limbo/total?style=for-the-badge&color=27272a&labelColor=09090b&label=DOWNLOADS)](https://github.com/uh616/limbo/releases)
[![Platform](https://img.shields.io/badge/Windows-x64-181a1f?style=for-the-badge&labelColor=09090b)](https://github.com/uh616/limbo/releases/latest)
[![Stack](https://img.shields.io/badge/Rust-Tauri_v2-181a1f?style=for-the-badge&labelColor=09090b)](https://github.com/uh616/limbo/releases/latest)
[![Website](https://img.shields.io/badge/6i6.lol-LIMBO-f4f4f5?style=for-the-badge&labelColor=09090b)](https://6i6.lol)
[![Telegram](https://img.shields.io/badge/Telegram-@solnechniyre6enok-181a1f?style=for-the-badge&labelColor=09090b)](https://t.me/solnechniyre6enok)
[![Twitch](https://img.shields.io/badge/Twitch-solnechniyre6enok-181a1f?style=for-the-badge&labelColor=09090b)](https://www.twitch.tv/solnechniyre6enok)

<h3>Монохромная тактическая консоль для <b>Diablo IV</b> на нативном Rust + Tauri v2: независимая ротация 6 скиллов по КД, Vision-детектор ХП (Barrier / Fortify / Poison / Colorblind), 4-уровневая защита от чата, карты, сундука и поиска, авто-крафт под любой монитор и интерактивная карта Helltide.</h3>

[**Скачать LIMBO для Windows (.exe)**](https://github.com/uh616/limbo/releases/latest) · [**Сайт 6i6.lol**](https://6i6.lol) · [**Telegram**](https://t.me/solnechniyre6enok) · [**Twitch**](https://www.twitch.tv/solnechniyre6enok) · [**YouTube**](https://www.youtube.com/@616minutes)

<sub><a href="README.md">English</a> · <b>Русский</b></sub>

</div>

---

## Почему LIMBO?

| Возможность | LIMBO (Rust + Tauri v2) | Обычные AHK-скрипты и кликеры |
|---|:---:|:---:|
| **Нативный движок Rust (установщик ~2 МБ, <1% CPU)** | Да | Нет |
| **Независимый планировщик 6 скиллов (`DPS · КД · Тайм · ХП% · Выкл`)** | Да | Линейные задержки |
| **Vision-детектор ХП сквозь Barrier, Fortify, Poison и фильтры дальтонизма** | Да | Ложные срабатывания |
| **Авто-пауза в Карте, Сундуке, Кузнеце, Оккультисте, Кодексе, Поиске и Чате** | Да | Ломают клики и перехватывают текст |
| **Порог удержания `ПКМ` (150 мс) — короткий клик никогда не дублируется** | Да | Ломают `Show Materials` и пины |
| **Универсальный авто-масштаб крафта под `1080p / 1440p / 4K / 21:9`** | Да | Жёсткие пиксели |
| **Живые таймеры World Boss / Helltide / Legion + карта поверх игры (`Alt+M`)** | Да | Нет |
| **Неактивирующий прозрачный HUD-оверлей (клики проходят сквозь)** | Да | Мигает и ворует фокус |
| **Автообновления с криптоподписью `Ed25519` в 1 клик** | Да | Ручная переустановка |
| **Нулевое вмешательство в память игры (только чтение экрана + Win32 ввод)** | Да | Зависит от реализации |

---

## Основные модули

### 1. Конструктор 3×2 и независимая ротация 6 скиллов
<div align="center">
  <img src="assets/shot-builder.png" alt="LIMBO — 6-Slot Skill Deck & Hold Macros" width="96%" />
</div>

### 2. Vision-движок и 4-уровневая защита ввода (без `F6` и без `Enter`)
- **Шар ХП:** работает сквозь **Ice Armor Barrier**, тёмный шов **Fortify**, яд (**Анти-яд**) и фильтры дальтонизма.
- **Сундук / Кузнец / Оккультист / Кодекс / Карта / Поиск / Чат:** свободный набор текста (`V`, `2`, `4`, `Q`, `R`, буквы и цифры) и одиночный `ПКМ` работают автоматически без `F6`.

<div align="center">
  <img src="assets/shot-calibration.png" alt="LIMBO — Live Vision Monitor & HSV Calibration" width="96%" />
</div>

### 3. Фарм-утилиты и авто-крафт под любое разрешение
<div align="center">
  <img src="assets/shot-craft.png" alt="LIMBO — Farm Utilities & Auto-Craft" width="96%" />
</div>

### 4. Живые мировые события и интерактивная карта Helltide (`Alt + M`)
<div align="center">
  <img src="assets/shot-events.png" alt="LIMBO — World Events & Helltide Map" width="96%" />
</div>

### 5. Система, тёмный аналоговый звук и автообновление (`Ed25519`)
<div align="center">
  <img src="assets/shot-system.png" alt="LIMBO — System Settings & Auto-Updater" width="96%" />
</div>

---

## Установка (Windows x64)

1. Откройте [**Releases → Latest**](https://github.com/uh616/limbo/releases/latest) и скачайте **`LIMBO_x.y.z_x64-setup.exe`**.
2. Запустите установщик (устанавливается в `%LOCALAPPDATA%`, права администратора не нужны; язык `RU / EN` переключается в шапке окна).
3. Новые версии прилетают автоматически по кнопке **`vX.Y.Z`** в верхней панели с проверкой подписи `Ed25519`.

---

<div align="center">
  <sub>Сделано с болью и любовью · <a href="https://6i6.lol">6i6.lol</a> · <a href="https://t.me/solnechniyre6enok">@solnechniyre6enok</a></sub>
</div>
