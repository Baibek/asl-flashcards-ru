# Карточки ASL на русском

Бесплатные карточки для тренировки алфавита американского жестового языка (ASL), чисел от 1 до 10 и жеста «Я тебя люблю» с помощью веб-камеры.

Сайт: https://baibek.github.io/asl-flashcards-ru/

Это русский перевод открытого проекта [ASL flashcards](https://github.com/eliutley1-hash/asl-flashcards) Эли Атли (Eli Utley). Вся логика и распознавание оставлены без изменений, переведён только текст интерфейса. Жесты здесь американские (ASL), а не русский жестовый язык.

На каждой карточке есть жест и рисунок формы руки. Поднимите руку к камере и повторите его. Когда жест распознан, карточка становится зелёной и отмечается. После последней карточки начинается тест без картинок; если не получается, нажмите «Подсказка».

## Сначала важное

Это тренажёр, а не учитель. Модель училась на руке автора оригинала, поэтому иногда ошибается, а алфавит — лишь малая часть ASL. Чтобы по-настоящему выучить язык, учитесь у глухих преподавателей.

## Запуск

Это одна HTML-страница без сборки. Раздайте папку любым статическим сервером и откройте в браузере:

```bash
python3 -m http.server 8000
```

Затем откройте http://localhost:8000. Камере нужен `localhost` или `https`.

Камера работает только на вашем устройстве. Ничего не записывается и не отправляется.

## Как распознаётся рука

- Отслеживание руки: [Google MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker), загружается с CDN.
- `asl-app/data.json` хранит формы руки как 3D-точки (21 на кадр), снятые с руки автора оригинала. Фотографий там нет.
- `asl-app/model.js` сравнивает вашу руку с этими точками и выбирает ближайший жест. J и Z распознаются как движения в воздухе. Для 10 нужно покачать рукой.

## Авторство

- Оригинальный проект и код: [Eli Utley](https://github.com/eliutley1-hash/asl-flashcards), лицензия MIT.
- Рисунки рук: [таблица ASL Галлодета](https://commons.wikimedia.org/wiki/File:Asl_alphabet_gallaudet.svg) на Wikimedia Commons, общественное достояние.
- Фото для 1–5: Mario Carneiro, Wikimedia Commons ([1](https://commons.wikimedia.org/wiki/File:1@BackForward.jpg), [2](https://commons.wikimedia.org/wiki/File:V@BackForward.jpg), [3](https://commons.wikimedia.org/wiki/File:3@BackForward.jpg), [4](https://commons.wikimedia.org/wiki/File:4@BackForward.jpg), [5](https://commons.wikimedia.org/wiki/File:5@BackForward.jpg)), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), повёрнуты и обрезаны. Изменённые копии `asl-app/hands/1.jpg`–`5.jpg` распространяются по той же лицензии.
- Фото «Я тебя люблю»: [Rodasmith, вырезано MagentaGreen](https://commons.wikimedia.org/wiki/File:ASL_ILY@Side-PalmForward_(Cut_out).jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), обрезано. Изменённая копия `asl-app/hands/ILY.jpg` распространяется по той же лицензии.

## Лицензия

Код под лицензией MIT (см. LICENSE, авторские права Eli Utley сохранены). У картинок свои лицензии, указанные выше.
