## I installed the extension, but it says "Failed to request video translation"

`This answer is relevant only if you use Chrome, Edge, Opera and other chrome-like browsers, or one of the following extensions: VioletMonkey, FireMonkey, GreaseMonkey, AdGuard, UserScripts.``

Just for this case, the [Cloudflare version was created расширения](https://raw.githubusercontent.com/ilyhalight/voice-over-translation/master/dist/vot-cloudflare.user.js) Thanks to it, all requests go through a special cloudflare worker, which serves as a proxy. Also, thanks to him, the extension can be used by people whose Yandex servers have been blocked.

## I want to create my own Cloudflare worker, what should I do?

You can easily create your own worker just by following [these instructions](https://github.com/ilyhalight/voice-over-translation/wiki/%5BEN%5D-Deploy-CloudflareWorker).

## I have an idea about the extension, where can I highlight it?

You can highlight all your ideas, suggestions and mistakes in [Issues](https://github.com/ilyhalight/voice-over-translation/issues).

## The translation button doesn't work for me, what should I do?

This option may not help in all cases, but it still takes place. Try the following:
   1. Go to Developer Tools (F12 или Ctrl+Shift+I)
   2. Go to  Application P.S. Some browsers do not have this option. In them, you must immediately go to Storage.
   3. Select Storage
   4. Select IndexedDB
   5. Click LMB on the line labeled  VOT (in Firefox you need to click RMB)
   6. Click Delete Database
   7. Reload the page



