## У меня не появилась кнопка расширения, что делать?

1. Проверьте, что загрузчик (Tampermonkey и т.п.) и само расширение включены
2. Проверьте, что Tampermonkey не просит вас включить режим разработчика
3. Проверьте консоль на наличие ошибок
4. Все еще не работает? Создайте [Issue](https://github.com/ilyhalight/voice-over-translation/issues) и подробно опишите все шаги для воспроизведения, а так же не забудьте добавить логи консоли

## Как включить "Обход Media CSP"? Или что делать, если нет озвучки у видео?

Для решения этой проблемы может быть несколько вариантов решений:

1. Обход через встроенный механизм обхода Media CSP

  1.1. Зайти на любой сайт, поддерживаемый скриптом

  1.2. Зайти в меню скрипта и перейти в настройки

  1.3. Активировать функцию "Обход Media CSP" (если функция не доступна, возможно, у вас выключен Web Audio API)

2. Обход через Tampermonkey

  1.1. Включите режим конфигурации "Опытный" в Tampermonkey

  1.2. В списке "Добавить TM в политику безопасности CSP:" установите значение "Да" (для некоторых сайтов может потребоваться установить "Удалить полностью (небезопасно)"

  1.3. Нажмите на кнопку "Сохранить"

  1.4. Перезагрузите страницу с видео 

3. Воспользуйтесь сторонними расширениями для браузера, которые полностью удаляют CSP со страницы

## Можно ли как-то переводить локальные видео?

Нет. Из-за того, что для перевода Яндексу необходим доступ к видео вы не можете перевести локальное видео, если не зальете его на какой-либо видеохостинг.

## Можно ли как-либо изменить финальную озвучку? (изменить голос, исправить ошибки и т.п.)

Нет. Озвучка происходит на серверах Яндекса и как-либо повлиять на нее нельзя.

## У меня есть идея касательно расширения, где я могу ее осветить?

> [!WARNING]
> Не забудьте проверить, что такого предложения еще не было.

Все ваши идеи, касательно расширения вы можете осветить в [Issues](https://github.com/ilyhalight/voice-over-translation/issues).

## Как скачать видео с переводом?

Для этого создана специальная консольная утилита [VOT-CLI](https://github.com/FOSWLY/vot-cli)

## Как использовать расширение с [FireMonkey](https://addons.mozilla.org/en-US/firefox/addon/firemonkey/)?

1. Установите расширение [FireMonkey](https://addons.mozilla.org/en-US/firefox/addon/firemonkey/)

<details>
 <summary>Установка</summary>
 
![изображение](https://github.com/user-attachments/assets/da745b2c-352f-48c1-8f4e-5f11c34620f5)

</details>


2. Скопируйте весь код из [vot.user.js](https://github.com/ilyhalight/voice-over-translation/blob/master/dist/vot.user.js)

<details>
 <summary>Правильное копирование кода</summary>
 
![изображение](https://github.com/user-attachments/assets/86d51e56-b219-4e5a-b8f4-63906fc4f133)

</details>

3. Зайдите в настройки FireMonkey (нажмите по иконке расширения -> Опции)
4. Перейдите во вкладку "Скрипты и стили" и добавьте новый скрипт

<details>
 <summary>Добавление скрипта</summary>
 
![firefox_Ko9wwEyRuH](https://github.com/user-attachments/assets/5782bc8f-ba14-4a43-a6d5-65195811b525)

4.1. Перейдите во вкладку "Скрипты и стили"

4.2. Нажмите на кнопку создания нового скрипта

4.3. Вставьте код скрипта

</details>

5. Добавьте правило `// @inject-into      page` перед строчкой начинающейся с `// @grant ...`

<details>
 <summary>Добавление правила</summary>
 
![изображение](https://github.com/user-attachments/assets/0b931639-c992-4349-ad42-e580b39c2f7a)

5.1. Найдите строчку начинающуюся с `// @grant ...`, в нашем примере это `// @grant          GM_addStyle`

5.2. Добавьте правило `// @inject-into      page` перед найденной строкой

</details>

6. Сохраните скрипт с помощью сочетания "Ctrl + S" или используя кнопку "Сохранить"

## Как использовать расширение с [User JS and CSS](https://tenrabbits.github.io/user-js-css-docs/ru/)?

1. Установите расширение [User JS and CSS](https://tenrabbits.github.io/user-js-css-docs/ru/)

<details>
 <summary>Установка</summary>
 
![изображение](https://github.com/user-attachments/assets/b2a2214b-e6c1-4c54-aa34-1b67ee163c50)
![изображение](https://github.com/user-attachments/assets/f4b15f47-2c47-4fab-93eb-dda826940f2c)

</details>

2. Скопируйте весь код из [vot.user.js](https://github.com/ilyhalight/voice-over-translation/blob/master/dist/vot.user.js)

<details>
 <summary>Правильное копирование кода</summary>
 
![изображение](https://github.com/user-attachments/assets/16f95b45-194d-4df8-8914-fdec3da66ddf)

</details>

3. Создайте новое правило и вставьте скопированный код

<details>
 <summary>Создание нового правила</summary>
 
![изображение](https://github.com/user-attachments/assets/cabb08c1-e26e-40c3-a2cf-3a42522dfb3d)

3.1. Нажимаем создать новое правило

3.2. Пишем название правила - `VOT`

3.3. Задаем URL паттерн по которому будет работать правило. На скриншоте используется паттерн `https://*/*` для работы на всех сайтах, если вам это не подходит, вы можете вручную указать все нужные сайты через запятую из строчек начинающихся на `// @match`, например: `*://*.youtube.com/*, *://*.youtube-nocookie.com/*`

<details>
 <summary>Пример строки начинающейся с "// @match"</summary>
 
![изображение](https://github.com/user-attachments/assets/1f3168e6-9f78-43ad-a2cf-6d1919150c63)

</details>

3.4. Вставляем скопированный код

3.5. Нажимаем "Сохранить" справа сверху

</details>

4. Создайте внешние модули для всех скриптов начинающихся с `// @require`. Не забудьте добавить полифил для GM_info.

<details>
 <summary>Создание внешних модулей</summary>

<details>
 <summary>Пример строки начинающейся с "// @require"</summary>
 
Здесь,

Выделенный фрагмент - ссылка на библиотеку.

Название библиотеки - Protobuf min.

![изображение](https://github.com/user-attachments/assets/7ec8accb-4820-4d86-87e3-b48214cf3e40)

</details>
 
![изображение](https://github.com/user-attachments/assets/72b14807-151a-4a00-8aff-31414fc81e4f)

4.1. Нажимаем слева на вкладку "Внешние модули"

4.2. Нажимаем на кнопку "Добавить новый"

4.3. Вводим название библиотеки (обычно понятно по названию файла в конце ссылки) и саму ссылку на библиотеку

4.4. Нажимаем на кнопку "Добавить"

* Примечание: иногда добавление криво работает и дублирует уже существующий скрипт. Перезагрузка страницы поможет это исправить.

Так необходимо проделать со всеми библиотеками из строчек начинающихся с `//@require`

4.5. Не забудьте добавить библиотеку "GM_info Polyfill", иначе расширение работать не будет:

```
https://gist.githubusercontent.com/ilyhalight/94313e32c9e5efa791de82306c390d5f/raw/5d6b12792fdac55260afcaa393772b3103c4a500/gm-info-polyfill.js
```

<details>
 <summary>Пример всех необходимых библиотек для версии расширения 1.5.3.1</summary>
 
 | №  | Название             | Ссылка                                                               |
 | -- | -------------------- | -------------------------------------------------------------------- |
 | 1  | Protobuf Min         | `https://cdn.jsdelivr.net/npm/protobufjs/dist/light/protobuf.min.js` |
 | 2  | HLS Light            | `https://cdn.jsdelivr.net/npm/hls.js/dist/hls.light.min.js`          |
 | 3  | GM_addStyle polyfill | `https://gist.githubusercontent.com/ilyhalight/6eb5bb4dffc7ca9e3c57d6933e2452f3/raw/7ab38af2228d0bed13912e503bc8a9ee4b11828d/gm-addstyle-polyfill.js`                               |
 | 4  | GM_info polyfill     | `https://gist.githubusercontent.com/ilyhalight/94313e32c9e5efa791de82306c390d5f/raw/5d6b12792fdac55260afcaa393772b3103c4a500/gm-info-polyfill.js`                                   |

</details>

</details>

5. Включите добавленные модули для правила VOT

<details>
 <summary>Включение модулей</summary>
 
![изображение](https://github.com/user-attachments/assets/07643b35-a0bb-40b4-aae0-259e405bd48e)

6. Готово. При обновление скрипта вам потребуется обновить, только, код правила и перекачать внешние модули (кнопка "Скачать повторно" появляется при нажатие редактировать на нужном модуле).

</details>

## Как использовать расширение в [qutebrowser](https://github.com/qutebrowser/qutebrowser/)?

1. Установите [qutebrowser](https://qutebrowser.org/doc/install.html)

2. Введите в браузере команду `:version`. На открывшейся странице найдите путь `Paths` - `data`

<details>
 <summary>Как выглядит</summary>
 
![изображение](https://github.com/user-attachments/assets/e660bba8-45e9-40e8-9598-7178160d3c10)

</details>

3. Скопируйте найденный путь и добавьте к нему в конце `/greasemonkey`

<details>
 <summary>Пример</summary>

Значение `data`: `/home/username/.local/share/qutebrowser`
 
Финальный путь: `/home/username/.local/share/qutebrowser/greasemonkey`

</details>

4. Закройте браузер

5. Создайте новый файл `vot.user.js` в полученном пути

6. Вставьте в только что созданный файл `vot.user.js` весь код из удаленного файла [vot.user.js](https://github.com/ilyhalight/voice-over-translation/blob/master/dist/vot.user.js)

<details>
 <summary>Правильное копирование кода</summary>
 
![изображение](https://github.com/user-attachments/assets/86d51e56-b219-4e5a-b8f4-63906fc4f133)

</details>

7. Откройте локальный файл `vot.user.js`

8. Найдите в файле объявление функции `traverseDOM` (не перепутайте с вызовом функции)

<details>
 <summary>Как примерно выглядит эта функция</summary>
 
![изображение](https://github.com/user-attachments/assets/5faa8569-2269-495e-9577-fbed5ebe8d2f)

</details>

9. Замените код функции `traverseDOM` на

<details>
 <summary>Обновленный код</summary>

```js
traverseDOM(root) {
  if (!root) return;
  const elements = [root];

  if (root.querySelectorAll) {
    elements.push(...root.querySelectorAll("*"));
  }

  for (const element of elements) {
    if (element instanceof HTMLVideoElement) {
      this.checkVideoState(element);
    }

    if (element.shadowRoot) {
      this.traverseDOM(element.shadowRoot);
    }
  }
}
```

</details>

10. Чтобы исправить сохранение настроек найдите в коде `this.supportGM = ` и `this.supportGMPromises =` и замените код (значения), который идет после них на `false`

<details>
 <summary>Было / Стало</summary>
 
![было](https://github.com/user-attachments/assets/489c845a-180e-49bc-b197-22a8b735f680)

![стало](https://github.com/user-attachments/assets/116e460f-5f63-4da4-9438-d6f3eda0e4d8)

</details>

11. Сохраните файл

12. Запустите браузер с помощью команды `qutebrowser --debug --logfilter greasemonkey,js`, это нужно, чтобы все логи от расширения и браузерной консоли показывались в вашем терминале. После тестов вы можете запускать браузер как обычно

13. Перейдите на нужный сайт с видео (шаги 13-15 нужно выполнить один раз для каждого сайта)

14. Дождитесь появления кнопки перевода и откройте меню скрипта.

15. В меню скрипта установите значение `Включено` для функции `Режим проксирования` (`Proxying mode`) т.к. без этого вы будете получать ошибку при попытке запросить перевод

16. Готово. Шаги 13-15 нужно выполнять один раз для каждого сайта

## Я хочу создать и использовать свой vot-worker, что мне делать?

Для деплоя своего vot-worker рекомендуем ознакомиться с репозиторием [vot-worker](https://github.com/FOSWLY/vot-worker). Подробная инструкция описана в соответствующей папке внутри репозитория воркера.

Для того, чтобы сменить домен воркера откройте меню расширения на любом сайте и в самом низу введите адрес vot-worker.