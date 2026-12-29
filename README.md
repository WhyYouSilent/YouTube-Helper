<div align="center">
  <img src="./project-header.png" width="100%" alt="YouTube Helper — by WhyYouSilent">
  <p><b>Моё расширение для YouTube — чтобы всё нужное было под рукой.</b></p>
  <p><a href="https://github.com/WhyYouSilent/YouTube-Helper/releases/latest"><img src="./download-button.png" width="238" alt="Скачать последнюю версию"></a></p>
  <p>Windows 10/11 x64 · <a href="https://github.com/WhyYouSilent/YouTube-Helper/releases">Все релизы</a> · <a href="https://t.me/silentnotfound">Telegram</a></p>
</div>

## Что есть внутри

| Плеер | Инструменты и Studio |
| :--- | :--- |
| Фильтры, зеркало, скорость | Снимки, GIF, закладки и таймкоды |
| Повтор фрагмента, таймер сна | Локальный монтаж видео и аудио |
| Автопропуск спонсорских вставок | Сохранение разрешённых медиа в MP4/MP3 |
| Распознавание музыки | Аналитика ролика и поиск по субтитрам |

**7 тем · Настраиваемые кнопки под видео · Быстрая панель `Alt+M`**

## Как выглядит

![Studio — локальная медиастудия](./studio.png)

<details>
<summary>Ещё скриншоты</summary>

![Studio — сравнение до и после](./studio-compare.png)

![Установщик — демонстрационный экран](./installer.png)

</details>

<sub>Демонстрационные экраны Studio с компоновкой 4.4.1. Видео: NASA / Sophia Roberts & Scott Wiessinger ([источник](https://science.nasa.gov/svs/the-roman-space-telescope-just-before-integration-beauty-shots/)).</sub>

## Установка

1. Скачай EXE из [Releases](https://github.com/WhyYouSilent/YouTube-Helper/releases/latest) и запусти установщик.
2. Выбери папку. Helper и проверяемые зависимости подготовятся автоматически; нужен интернет.
3. Открой управление расширениями браузера, включи режим разработчика и один раз загрузи папку `Extension`.
4. Обнови YouTube и нажми `Alt+M`.

**Обновление:** когда Helper предлагает новую версию, скачай EXE с GitHub, выбери ту же папку, нажми «Обновить» у расширения в браузере и перезагрузи YouTube. Не удаляй рабочее расширение перед обновлением.

<details>
<summary>Совместимость, безопасность и сторонние сервисы</summary>

Windows 10/11 x64. Установщик не подписан: сверяй SHA-256 в Assets. Полный цикл проверок всех Chromium-браузеров и GPU ещё не завершён. Используй загрузку и обработку материалов, на которые у тебя есть права.

Автопропуск использует [SponsorBlock](https://sponsor.ajay.app/) ([CC BY-NC-SA 4.0](https://github.com/ajayyy/SponsorBlock/wiki/Database-and-API-License), личное некоммерческое использование), а не блокирует обычную рекламу YouTube. Дизлайки — приблизительная оценка [Return YouTube Dislike](https://github.com/Anarios/return-youtube-dislike). Распознавание выполняется по нажатию и отправляет до 10 секунд звука стороннему сервису; доступность результата зависит от сервиса. Аналитика основана на публичных данных. Studio обрабатывает локальные файлы; действуют ограничения размера и длительности. Лицензии Python, FFmpeg, Node.js, yt-dlp, ShazamIO и других компонентов описаны в комплекте. Независимый проект.

</details>

---

<div align="center">
  <b>by WhyYouSilent</b> · <a href="https://github.com/WhyYouSilent/YouTube-Helper/issues">Сообщить о баге</a> · <a href="https://t.me/silentnotfound">Новости</a>
</div>
