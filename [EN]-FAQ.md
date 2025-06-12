## I don't have an extension button, what should I do?

1. Check that the loader (Tampermonkey, etc.) and the extension itself are enabled
2. Check that Tampermonkey does not ask you to enable Developer mode
3. Check the console for errors
4. Still not working? Create an [Issue](https://github.com/ilyhalight/voice-over-translation/issues) and describe in detail all the steps for playback, as well as do not forget to add console logs

## How do I enable "Media CSP Bypass"? Or what should I do if the video doesn't have voice acting?

There may be several possible solutions to solve this problem:

1. Bypass via the built-in Media CSP bypass mechanism

  1.1. Go to any website supported by the script

  1.2. Go to the script menu and go to settings

  1.3. Activate the "Bypass MediaCSP" function (if the function is not available, you may have disabled the Web Audio API)

2. Bypass through Tampermonkey

  1.1. Enable the "Experienced" configuration mode in Tampermonkey

  1.2. In the "Add TM to CSP Security Policy:" list, set the value to "Yes" (for some sites, you may need to set "Delete completely (unsafe)"

  1.3. Click on the "Save" button

  1.4. Reload the video page 

3. Use third-party browser extensions that completely remove CSP from the page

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

## How to use the extension with [FireMonkey](https://addons.mozilla.org/en-US/firefox/addon/firemonkey/)?

1. Install the [FireMonkey](https://addons.mozilla.org/en-US/firefox/addon/firemonkey/) extension

<details>
 <summary>Installation</summary>
 
![image](https://github.com/user-attachments/assets/da745b2c-352f-48c1-8f4e-5f11c34620f5)

</details>

2. Copy all the code from [vot.user.js](https://github.com/ilyhalight/voice-over-translation/blob/master/dist/vot.user.js)

<details>
 <summary>Correct code copying</summary>
 
![image](https://github.com/user-attachments/assets/86d51e56-b219-4e5a-b8f4-63906fc4f133)

</details>

3. Go to the FireMonkey settings (click on the extension icon -> Options)
4. Go to the "Scripts and Styles" tab and add a new script

<details>
 <summary>Adding a script</summary>
 
![firefox_Ko9wwEyRuH](https://github.com/user-attachments/assets/5782bc8f-ba14-4a43-a6d5-65195811b525)

4.1. Go to the "Scripts and Styles" tab

4.2. Click on the button to create a new script

4.3. Insert the script code

</details>

5. Add the rule `// @inject-into page` before the line starting with `// @grant ...`

<details>
 <summary>Adding a rule</summary>
 
![image](https://github.com/user-attachments/assets/0b931639-c992-4349-ad42-e580b39c2f7a)

5.1. Find the line starting with `// @grant ...`, in our example it is `// @grant GM_addStyle`

5.2. Add the rule `// @inject-into page` before the found line

</details>

6. Save the script using the combination "Ctrl + S" or using the "Save" button

## How to use the extension with [User JS and CSS](https://tenrabbits.github.io/user-js-css-docs/)?

1. Install the [User JS and CSS](https://tenrabbits.github.io/user-js-css-docs/) extension

<details>
 <summary>Installation</summary>
 
![image](https://github.com/user-attachments/assets/b2a2214b-e6c1-4c54-aa34-1b67ee163c50 )
![image](https://github.com/user-attachments/assets/f4b15f47-2c47-4fab-93eb-dda826940f2c )

</details>

2. Copy all the code from [vot.user.js](https://github.com/ilyhalight/voice-over-translation/blob/master/dist/vot.user.js)

<details>
 <summary>Correct code copying</summary>
 
![image](https://github.com/user-attachments/assets/16f95b45-194d-4df8-8914-fdec3da66ddf )

</details>

3. Create a new rule and paste the copied code

<details>
 <summary>Creating a new rule</summary>
 
![image](https://github.com/user-attachments/assets/cabb08c1-e26e-40c3-a2cf-3a42522dfb3d )

3.1. Click create a new rule

3.2. We write the name of the rule - `VOT`

3.3. We set the URL pattern according to which the rule will work. The screenshot uses the `https://*/*` pattern to work on all sites, if this does not suit you, you can manually specify all the necessary sites separated by commas from lines starting with `// @match`, for example: `*://*.youtube.com /*, *://*.youtube-nocookie.com /*`

<details>
 <summary>Example of a string starting with "// @match"</summary>
 
![image](https://github.com/user-attachments/assets/1f3168e6-9f78-43ad-a2cf-6d1919150c63 )

</details>

3.4. Paste the copied code

3.5. Click "Save" on the top right

</details>

4. Create external modules for all scripts starting with `// @require'. Don't forget to add a polyfile for GM_info.

<details>
 <summary>Creating external modules</summary>

<details>
 <summary>Example of a string starting with "// @require"</summary>
 
Here,

The highlighted fragment is a link to the library.

The name of the library is Protobuf min.

![image](https://github.com/user-attachments/assets/7ec8accb-4820-4d86-87e3-b48214cf3e40 )

</details>
 
![image](https://github.com/user-attachments/assets/72b14807-151a-4a00-8aff-31414fc81e4f )

4.1. Click on the "External modules" tab on the left

4.2. Click on the "Add new" button

4.3. Enter the name of the library (usually it is clear by the name of the file at the end of the link) and the link to the library itself

4.4. Click on the "Add" button

* Note: Sometimes adding works crookedly and duplicates an existing script. Reloading the page will help fix this.

This must be done with all libraries from lines starting with `//@require`

4.5. Do not forget to add the "GM_info Polyfill" library, otherwise the extension will not work:

```
https://gist.githubusercontent.com/ilyhalight/94313e32c9e5efa791de82306c390d5f/raw/5d6b12792fdac55260afcaa393772b3103c4a500/gm-info-polyfill.js
```

<details>
 <summary>An example of all the necessary libraries for the extension version 1.5.3.1</summary>
 
 | No. | Name | Link |
 | -- | -------------------- | -------------------------------------------------------------------- |
 | 1  | Protobuf Min         | `https://cdn.jsdelivr.net/npm/protobufjs/dist/light/protobuf.min.js` |
 | 2  | HLS Light            | `https://cdn.jsdelivr.net/npm/hls.js/dist/hls.light.min.js`          |
 | 3  | GM_addStyle polyfill | `https://gist.githubusercontent.com/ilyhalight/6eb5bb4dffc7ca9e3c57d6933e2452f3/raw/7ab38af2228d0bed13912e503bc8a9ee4b11828d/gm-addstyle-polyfill.js`                               |
 | 4  | GM_info polyfill     | `https://gist.githubusercontent.com/ilyhalight/94313e32c9e5efa791de82306c390d5f/raw/5d6b12792fdac55260afcaa393772b3103c4a500/gm-info-polyfill.js`                                   |

</details>

</details>

5. Enable the added modules for the VOT rule

<details>
 <summary>Enabling modules</summary>
 
![image](https://github.com/user-attachments/assets/07643b35-a0bb-40b4-aae0-259e405bd48e )

6. It's done. When updating the script, you will only need to update the rule code and download external modules (the "Download again" button appears when you click edit on the desired module).

</details>

## How to use the extension with [qutebrowser](https://github.com/qutebrowser/qutebrowser/)?

1. Install [qutebrowser](https://qutebrowser.org/doc/install.html)

2. Input `:version` in browser. On the page that opens, find the path `Paths` - `data`

<details>
 <summary>What it looks like</summary>
 
![image](https://github.com/user-attachments/assets/e660bba8-45e9-40e8-9598-7178160d3c10)

</details>

3. Copy the found path and add `/greasemonkey` to it at the end

<details>
 <summary>Example</summary>

Value of `data`: `/home/username/.local/share/qutebrowser`
 
Final path: `/home/username/.local/share/qutebrowser/greasemonkey`

</details>

4. Close browser

5. Create a new file `vot.user.js` in the received path

6. Paste it into the newly created file `vot.user.js` all the code from the remote file [vot.user.js](https://github.com/ilyhalight/voice-over-translation/blob/master/dist/vot.user.js)

<details>
 <summary>Correct code copying</summary>
 
![image](https://github.com/user-attachments/assets/86d51e56-b219-4e5a-b8f4-63906fc4f133)

</details>

7. Open local file `vot.user.js`

8. Find the function declaration `traverseDOM` in the file (don't confuse it with a function call)

<details>
 <summary>This is what this function looks like</summary>
 
![image](https://github.com/user-attachments/assets/5faa8569-2269-495e-9577-fbed5ebe8d2f)

</details>

9. Replace the `traverseDOM` function code with

<details>
 <summary>Updated code</summary>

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

10. To fix saving the settings, find `this.support GM =` and `this.supportGMPromises =` in the code and replace the code (values) that comes after them with `false`

<details>
 <summary>Before / After</summary>
 
![before](https://github.com/user-attachments/assets/489c845a-180e-49bc-b197-22a8b735f680)

![after](https://github.com/user-attachments/assets/116e460f-5f63-4da4-9438-d6f3eda0e4d8)

</details>

11. Save file

12. Launch the browser using the `qutebrowser --debug --logfilter greasemonkey,js` command so that all logs from the extension and the browser console are displayed in your terminal. After the tests, you can start the browser as usual.

13. Go to the desired site with the video (steps 13-15 must be completed once for each site)

14. Wait for the translation button to appear and open the script menu.

15. In the script menu, set the value `Enabled` for the function `Proxying mode` because without it you will receive an error when trying to request a transfer.

16. Done. Steps 13-15 must be performed once for each site.

## I want to create and use my vot-worker, what should I do?

To deploy your vot-worker, we recommend that you familiarize yourself with the [vot-worker](https://github.com/FOSWLY/vot-worker) repository. Detailed instructions are described in the corresponding folder inside the worker repository.

To change the worker's domain, open the extension menu on any site and enter the vot-worker address at the very bottom.