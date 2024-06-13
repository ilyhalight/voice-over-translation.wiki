## What should I do if I installed the extension, but it says "Failed to request video translation"? Or why do I need the cloudflare version of the extension?

> [!TIP]
> This answer is relevant if you are a user of Violetmonkey, FireMonkey, GreaseMonkey, AdGuard, OrangeMonkey, UserScripts and some specific browsers. It will also be relevant for users with blocked Yandex servers.

A [Cloudflare version of the extension](https://raw.githubusercontent.com/ilyhalight/voice-over-translation/master/dist/vot-cloudflare.user.js) was created for this case. Thanks to her, all requests go through a special [vot-worker](https://github.com/FOSWLY/vot-worker).

## I don't have an extension button, what should I do?

1. Check that the loader (Tampermonkey, etc.) and the extension itself are enabled
2. Check that Tampermonkey does not ask you to enable Developer mode
3. Check the console for errors
4. Still not working? Create an [Issue](https://github.com/ilyhalight/voice-over-translation/issues) and describe in detail all the steps for playback, as well as do not forget to add console logs

## When activating the translation, it says "The audio format is not supported" ("Формат аудио не поддерживается")

There may be several possible solutions to solve this problem:

1. Enable the addition of extensions to the CSP policy via Tampermonkey

    1.1. Enable the "Advanced" configuration mode in Tampermonkey

    1.2. In the "Add TM to CSP" list, set the value to "Yes"

    1.3. Click on the "Save" button

    1.4. Reload the video page

  2. If your Yandex servers are blocked, then install [Cloudflare version of the extension](https://raw.githubusercontent.com/ilyhalight/voice-over-translation/master/dist/vot-cloudflare.user.js) and enable audio proxying in the settings.

  3. **[Check](https://github.com/ilyhalight/voice-over-translation/wiki/%5BRU%5D-Supported-sites)**, that the site where you are translating does not require additional actions in the form of a complete shutdown of CSP.

## Is there any way to translate local videos?

No. Due to the fact that Yandex needs access to the video for translation, you cannot translate a local video unless you upload it to some video hosting service.

## Is there any way to change the final voiceover? (change the voice, correct mistakes, etc.)

No. Voice acting takes place on Yandex servers and cannot be influenced in any way.

## I have an idea about the extension, where can I say it?

> [!WARNING]
> Don't forget to check that there hasn't been such an offer yet.

You can write all your ideas about the extension in [Issues](https://github.com/ilyhalight/voice-over-translation/issues).

## How do I download a video with a translation?

A special console utility [VOT-CLI](https://github.com/FOSWLY/vot-cli) has been created for this purpose

## I want to create and use my vot-worker, what should I do?

> [!TIP]
> You may only need your vot-worker for the [Cloudflare version of the extension](https://raw.githubusercontent.com/ilyhalight/voice-over-translation/master/dist/vot-cloudflare.user.js)

To deploy your vot-worker, we recommend that you familiarize yourself with the [vot-worker](https://github.com/FOSWLY/vot-worker) repository. Detailed instructions are described in the corresponding folder inside the worker repository.

To change the worker's domain, open the extension menu on any site and enter the vot-worker address at the very bottom.