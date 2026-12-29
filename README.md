<div align="center">
  <img src="./hero.png" width="100%" alt="YouTube Helper">
  <img src="./cat.png" width="64" alt="">
  <h1>YouTube Helper</h1>
  <p>Моё расширение для YouTube — чтобы всё нужное было под рукой.</p>
  <p><a href="https://github.com/WhyYouSilent/YouTube-Helper/releases/latest"><b>⬇ Скачать последнюю версию</b></a> · Windows x64 · <a href="https://t.me/silentnotfound">Telegram</a></p>
</div>

## Что я добавил

| Плеер | Возможности |
| :--- | :--- |
| Фильтры, зеркало, скорость | Автопропуск спонсорских вставок |
| Повтор фрагмента, таймер | Распознавание музыки |
| Снимки, GIF, закладки | Studio для видео, аудио и GIF |
| 7 тем и свои кнопки | Проверка обновлений через GitHub |

## Интерфейс

![Установщик](./installer.png)

![Studio](./studio.png)

<sub>Демонстрационные экраны: установщик с примером пути; Studio с сохранённой компоновкой 4.4.1. Видео: NASA / Sophia Roberts & Scott Wiessinger ([источник](https://science.nasa.gov/svs/the-roman-space-telescope-just-before-integration-beauty-shots/)).</sub>

## Установка

1. Скачай `YouTube-Helper-*.exe` из [Releases](https://github.com/WhyYouSilent/YouTube-Helper/releases/latest) и запусти установщик.
2. Выбери папку. Helper и зависимости подготовятся автоматически (нужен интернет).
3. Включи режим разработчика браузера и один раз загрузи папку `Extension`. На YouTube нажми `Alt+M`.

> Расширение само предложит обновиться, когда выйдет новая версия. Кнопка открывает релиз GitHub; запусти новый EXE в ту же папку и обнови расширение. Первый переход 4.4.2 → 4.4.3 сейчас проверяется.

<details>
<summary>Совместимость, безопасность и сторонние сервисы</summary>

Windows 10/11 x64. Установщик не подписан: сверяй SHA-256 в Assets. Не удаляй расширение при обновлении; сохрани резервную копию настроек. Полный цикл проверок всех Chromium-браузеров и GPU ещё не завершён. Используй загрузку и обработку материалов, на которые у тебя есть права.

Автопропуск использует [SponsorBlock](https://sponsor.ajay.app/) ([CC BY-NC-SA 4.0](https://github.com/ajayyy/SponsorBlock/wiki/Database-and-API-License), личное некоммерческое использование), а не блокирует обычную рекламу YouTube. Дизлайки — приблизительная оценка [Return YouTube Dislike](https://github.com/Anarios/return-youtube-dislike). Распознавание выполняется по нажатию и отправляет до 10 секунд звука стороннему сервису; доступность результата зависит от сервиса. Аналитика основана на публичных данных. Studio обрабатывает локальные файлы; действуют ограничения размера и длительности. Лицензии Python, FFmpeg, Node.js, yt-dlp, ShazamIO и других компонентов описаны в комплекте. Независимый проект.

</details>

<div align="center">
  <b>by WhyYouSilent</b> · <a href="https://github.com/WhyYouSilent/YouTube-Helper/issues">Сообщить о баге</a>
</div>
