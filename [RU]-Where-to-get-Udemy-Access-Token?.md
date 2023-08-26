Возможно вы задаетесь вопросом, а для чего нужен Udemy Access Token? Отвечаю, Udemy Access Token необходим для извлечения ссылки на видео и субтитры из API Udemy. Без данных ссылок перевод Udemy не возможен.

### Срок действия Access Token: 30 дней с момента входа в аккаунт Udemy

## Инструкция по получению токена
1. Зайдите в свой аккаунт Udemy
2. Перейдите на любое видео любого курса
3. Зайдите в инструменты разработчика (F12 или Ctrl+Shift+I)
4. Перейдите в Приложение (Application) P.S. В некоторых браузерах этот пункт отсутствует. В них необходимо сразу перейти в Хранилище (Storage)
5. Выберите Хранилище (Storage)
6. Выберите Файлы cookie (Cookies), в появившемся меню выберите `https://www.udemy.com`

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/06bb49b7-486f-4def-96ec-24ebb5096320)

7. Найдите поле у которого в Название (Name) будет написано `access_token` и скопируйте его Значение (Value)

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/24598781-dff9-4587-b5af-f0f4f3c32a70)

8. Откройте меню расширения

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/cf94cab3-d297-4cb2-93b9-08ce7f06abf8)

9. Нажмите на кнопку Данные Udemy (Udemy data), введите скопированный Access Token и нажмите ОК

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/4d2956f3-724e-4d18-95e9-2b104552ca8d)

10. Страница перезагрузится и вы сможете использовать перевод

11. Спустя ~30 дней вам нужно будет повторить эту инструкцию снова