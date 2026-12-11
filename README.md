# portal-media

Фото каталога сайта салона «Портал» ([portal-demo](https://github.com/Cerberus-ded/portal-demo)), которые не помещаются
в сам сайт: GitHub Pages публикует не больше 1 ГБ на репозиторий.

Сейчас здесь пакеты фото обоев: `andrearossi/`, `allori/`, `bartalucci/`, `borzagi/` (`covers.json` — обложки коллекций,
`s-<коллекция>.json` и `l-<коллекция>.json` — фото дизайнов, base64 WebP). Страницы сайта берут их по адресу `../portal-media/`,
то есть https://cerberus-ded.github.io/portal-media/.

Руками здесь ничего не правится: пакеты собирает `tools/build31.mjs` и `tools/build_demo31.py` в portal-demo (папка `_build/media`),
порядок переноса описан в CLAUDE.md portal-demo. Публикуется через GitHub Pages из корня ветки `main` (файл `.nojekyll` обязателен).
