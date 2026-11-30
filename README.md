# chipmark.fi

Сайт Chipmark для GitHub Pages: одна страница-витрина и три коротких адреса.

| Адрес | Что делает сейчас | Что поменять потом |
| --- | --- | --- |
| chipmark.fi | главная страница | — |
| chipmark.fi/ig | перенаправляет на instagram.com/chipmark.fi | — |
| chipmark.fi/palaute | отзыв по почте | вставить ссылку на Google-форму так же, в `palaute/index.html` |
| chipmark.fi/tilaus | заказ по почте | при желании ссылку на форму заказа, в `tilaus/index.html` |
| chipmark.fi/summain | история сумматора с фото платы и Premium-версия | — |
| chipmark.fi/k | заказ по почте, промокод KORTTI | А/Б-тест: сюда ведёт 3D-визитка (одна для всех) |
| chipmark.fi/m | заказ по почте, промокод MERKKI | А/Б-тест: сюда ведёт бумажная закладка-купон |

## Как опубликовать

1. Создать на GitHub публичный репозиторий, например `chipmark-site`, и загрузить в него все файлы из этой папки (вместе с файлом `CNAME`).
2. Settings → Pages → Source: «Deploy from a branch», ветка `main`, папка `/ (root)`.
3. У регистратора домена chipmark.fi добавить DNS-записи типа A для корня домена:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   Записи для почты (MX) не трогать.
4. Settings → Pages → Custom domain: `chipmark.fi`, дождаться проверки и включить «Enforce HTTPS».

Перед этим сверьте адреса из шага 3 с актуальной инструкцией GitHub: docs.github.com → Pages → «Managing a custom domain».

## Картинки

Изображения закладок лежат в `img/`. Если появится новый дизайн, добавьте картинку туда и новый блок `<figure class="item">` в `index.html`.
