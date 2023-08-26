Perhaps you are wondering why Udemy Access Token is needed? I answer, Udemy Access Token is needed to extract links to videos and subtitles from the Udemy API. Udemy translation is not possible without these links.

### Access Token validity period: 30 days from the moment you log in to your Udemy account

## Инструкция по получению токена
1. Log in to your Udemy account
2. Go to any video of any course
3. Go to the Developer tools (F12 или Ctrl+Shift+I)
4. Go to the Application P.S.Some browsers do not have this option. In them, you must immediately go to the Storage
5. Select Storage
6. Select Cookies, in the menu that appears, select `https://www.udemy.com`

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/06bb49b7-486f-4def-96ec-24ebb5096320)

7. Find the field that has `access_token` written in the Name and copy its Value

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/24598781-dff9-4587-b5af-f0f4f3c32a70)

8. Open the extensions menu

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/cf94cab3-d297-4cb2-93b9-08ce7f06abf8)

9. Click on the Udemy data button, enter the copied Access Token and click OK

![image](https://github.com/ilyhalight/voice-over-translation/assets/62353659/4d2956f3-724e-4d18-95e9-2b104552ca8d)

10. The page will reload and you will be able to use the translation

11. After ~30 days, you will need to repeat this instruction again