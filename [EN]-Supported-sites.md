On this page you can see a list of supported sites and their limitations.

## YouTube
It is the main supported website and has some additional features of its own.

Status: [✅] Working

Available (sub)domains:
1. [www.youtube.com](https://www.youtube.com)
2. [m.youtube.com](https://m.youtube.com)
3. [www.youtube-nocookie.com](https://www.youtube-nocookie.com)
4. [www.youtubekids.com](https://www.youtubekids.com)

Available paths:
1. /watch
2. /embed
3. /?v=VIDEO_ID

Additional functions:
1. Sync the video volume with the translation volume
2. Prohibition of video translation from the native language

Limitations:
1. Shorts are not supported (/shorts)
2. Does not work in video preview

## Twitch

Status: [✅] Working

Available (sub)domains:
1. [www.twitch.tv](https://www.twitch.tv)
2. [m.twitch.tv](https://m.twitch.tv)
3. [player.twitch.tv](https://player.twitch.tv)
4. [clips.twitch.tv](https://clips.twitch.tv)

Available paths:
1. /videos
2. /embed
3. /NICKNAME/clip
4. /?video=VIDEO_ID (used only for player.twitch.tv)

## VK

Status: [✅] Working

Available (sub)domains:
1. [vk.ru](https://vk.ru)
2. [vk.com](https://vk.com)
3. [m.vk.com](https://m.vk.com)

Available paths:
1. /video-xxxxxxxxx_xxxxxxxxx
2. /?z=VIDEO_ID
3. /video_ext.php?oid=VIDEO_ID_PART_ONE&id=VIDEO_ID_PART_TWO (used for embedded videos)

Limitations:
1. When switching to the next video, you may need to double-click on the button
2. Translation of videos embedded in conversations, feed or profile/group wall is not available
3. Translation is not available on the mobile version of the site (you need to use the PC mode)
4. VK Clips translation is unavailable

## OK

Status: [✅] Working

Available (sub)domains:
1. [ok.ru](https://ok.ru)

Available paths:
1. /video/VIDEO_ID

## Twitter

Status: [⚠️] Requires additional actions to work 

Available (sub)domains:
1. [twitter.com](https://twitter.com)

Available paths:
1. /status

Limitations:
1. To work, you need to completely disable CSP for Twitter. You can use both third-party extensions that allow you to disable CSP for a specific site, or use cutting CSP using Tampermonkey.
2. Translation in the feed and comments doesn't work (Works only in open videos)

## 9GAG

Status: [✅] Working

Available (sub)domains:
1. [9gag.com](https://9gag.com)

Available paths:
1. /gag

Limitations:
1. The translation in the feed does not work (Works only in open videos)

## Rutube

Status: [✅] Working

Available (sub)domains:
1. [rutube.ru](https://rutube.ru)

Available paths:
1. /video
2. /play/embed

## Bilibili

Status: [✅] Working

Available (sub)domains:
1. [bilibili.com](https://bilibili.com)

Available paths:
1. /video
2. /?bvid=VIDEO_ID (used for embedded videos)

## Video Mail.ru

Status: [✅] Working

Available (sub)domains:
1. [my.mail.ru](https://my.mail.ru)

Available paths:
1. /v/NICKNAME/video
2. /mail/NICKNAME/video
3. TODO: add https://my.mail.ru/video/embed/VIDEO_ID

## Vimeo

Status: [✅] Working

Available (sub)domains:
1. [vimeo.com](https://vimeo.com)

Available paths:
1. /VIDEO_ID
2. /CHANNEL_ID/VIDEO_ID

Limitations:
1. Translation is not available for player.vimeo.com due to strict CSP

## PornHub

Status: [✅] Working

Available (sub)domains:
1. [pornhub.com](https://pornhub.com)

Available paths:
1. /view_video.php?viewkey=
2. /embed

Limitations:
1. Translation is not available for PH Premium

## XVideos

Status: [⚠️] Requires additional actions to work in chrome-like browsers

Available (sub)domains:
1. [xvideos.com](https://xvideos.com)

Available paths:
1. /VIDEO_ID/VIDEO_NAME

Limitations:
1. To work in chrome-like browsers, you may need an additional **[extension](https://chrome.google.com/webstore/detail/disable-content-security/ieelmcmcagommplceebfedjlakkhpden/related)**

## Coursera

Status: [✅] Working

Available (sub)domains:
1. [coursera.org](https://coursera.org)

Available paths:
1. /learn/NAME/lecture/XXXX

Limitations:
1. To work, you need to be logged in to your Coursera account.
2. If the course does not have subtitles in your language, the translation will not be performed.

## Udemy

Status: [⚠️] Requires additional actions to work

Available (sub)domains:
1. [udemy.com](https://www.udemy.com)

Available paths:
1. /course/NAME/learn/lecture/XXXX

Limitations:
1. To work, [you need to set Access Token](https://github.com/ilyhalight/voice-over-translation/wiki/%5BEN%5D-Where-to-get-Udemy-Access-Token%3F).
2. To work, you need to be logged into a Udemy account.
3. If the course does not have subtitles in your language, the translation will not be performed.

## FaceBook

Status: [⚠️] Requires additional actions to work

Available (sub)domains:
1. [facebook.com](https://www.facebook.com)

Available paths:
1. /*/videos/*
1. /*/reel/*

Limitations:
1. To work, you need to completely disable CSP for Facebook. You can use both third-party extensions that allow you to disable CSP for a specific site, or use cutting CSP using Tampermonkey.

## TikTok

Status: [✅] Working

Available (sub)domains:
1. [tiktok.com](https://tiktok.com)

Available paths:
1. /@NICK/video/VIDEO_ID

Limitations:
1. Translation in the feed does not work (Works only in open videos)

## Rumble

Status: [✅] Working

Available (sub)domains:
1. [rumble.com](https://rumble.com)

Available paths:
1. *

Limitations:
1. Stream translation doesn't work

## EPorner

Status: [✅] Working

Available (sub)domains:
1. [eporner.com](https://www.eporner.com)

Available paths:
1. *

## Peertube

Status: [✅] Working

Available (sub)domains:
1. [tube.shanti.cafe](https://tube.shanti.cafe)
2. and some others (you can add your own instances)

Available paths:
1. *

Limitations:
1. You will not be able to add some modified instances, for example, libre.video.

## Dailymotion

Status: [⚠️] Works with limitations

Available (sub)domains:
1. [geo.dailymotion.com](https://geo.dailymotion.com) (embedded player, on www.dailymotion.com It works)

Available paths:
1. *

Limitations:
1. Reload the page before translating the video, otherwise you risk translating one of the old videos you watched. I haven't found a way to fix it.

## Trovo

Status: [✅] Working

Available (sub)domains:
1. [trovo.live](https://trovo.live) 

Available paths:
1. /s/NICK/VIDEO_ID

Limitations:
1. Stream translation doesn't work

## Yandex Disk

Status: [⚠️] Works with limitations

Available (sub)domains:
1. [disk.yandex.ru](https://disk.yandex.ru) 

Available paths:
1. /i/FILE_ID

Limitations:
1. To work, you need to change the option "Add TM to CSP security policy" to "Yes" (Tampermonkey -> Settings -> Configuration mode: "Experienced" -> Add TM to CSP Security Policy: "Yes")
2. It only works with public links

## Coursehunter

Status: [✅] Working

Available (sub)domains:
1. [coursehunter.net](https://coursehunter.net/) 

Available paths:
1. /course/COURSE_ID

## Alternative TikTok Frontends

### ProxiTok

Status: [✅] Working

Available (sub)domains:
1. [proxitok.pabloferreiro.es](https://proxitok.pabloferreiro.es)
2. and some others (you can add your own instances)

Available paths:
1. /@NICK/video/VIDEO_ID

Limitations:
1. Translation in the feed does not work (Works only in open videos)


## Alternative YouTube Frontends

### Piped

Status: [⚠️] Requires additional actions to work in chrome-like browsers

Available (sub)domains:
1. [piped.video](https://piped.video)
2. and some others (you can add your own instances)

Available paths:
1. /watch
2. /embed
3. /?v=VIDEO_ID

Limitations:
1. To work in chrome-like browsers, you may need an additional **[extension](https://chrome.google.com/webstore/detail/disable-content-security/ieelmcmcagommplceebfedjlakkhpden/related)**

### Invidious

Status: [⚠️] Requires additional actions to work in chrome-like browsers

Available (sub)domains:
1. [inv.vern.cc](https://inv.vern.cc)
2. and some others (you can add your own instances)

Available paths:
1. /watch
2. /embed
3. /?v=VIDEO_ID

Limitations:
1. To work in chrome-like browsers, you may need an additional **[extension](https://chrome.google.com/webstore/detail/disable-content-security/ieelmcmcagommplceebfedjlakkhpden/related)**