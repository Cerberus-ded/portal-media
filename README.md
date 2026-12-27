# portal-media

Фото каталога сайта салона «Портал» ([portal-demo](https://github.com/Cerberus-ded/portal-demo)), которые не помещаются
в сам сайт: GitHub Pages публикует не больше 1 ГБ на репозиторий.

Сейчас здесь фото обоев всех фабрик (`andrearossi/`, `allori/`, `bartalucci/`, `borzagi/`, `marburg/`, `grandeco/`, `rasch/`,
`artsimple/`, `hygge/`): `covers.json` и `i/<коллекция>.webp` — обложки коллекций, `s-<коллекция>.json` — мелкие фото дизайнов
(base64 WebP), `l/<код>.webp` — крупное фото дизайна, `n/<код>-<k>.webp` — его интерьеры, `d-<коллекция>.json` — характеристики
артикулов и другие цвета для карточки дизайна. В `foto/` фото фотоотчётов главной: готовые объекты из постов группы ВК,
`<объект>-<n>-480.webp` для сетки и `-1280.webp` для просмотра крупно (их делает `tools/foto_photos.py` в portal-demo, список объектов в `r31/foto.json`).
Ещё здесь плитка Dako (`dako/`): `covers.json`, `s-<коллекция>.json` и `l-<коллекция>.json` — мелкие и крупные фото плитки (base64 WebP),
`i/<коллекция>.webp` — интерьер коллекции.
Страницы сайта берут их по адресу `../portal-media/`,
то есть https://cerberus-ded.github.io/portal-media/.

Руками здесь ничего не правится: пакеты собирает `tools/build31.mjs` и `tools/build_demo31.py` в portal-demo (папка `_build/media`),
порядок переноса описан в CLAUDE.md portal-demo. Публикуется через GitHub Pages из корня ветки `main` (файл `.nojekyll` обязателен).
