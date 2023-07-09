Video instructions: [**video by mynovelhost**](https://raw.githubusercontent.com/mynovelhost/voice-over-translation/master/how_to_create_custom_worker.mp4)

Text instructions:
1. Register in [Cloudflare Dashboard](https://dash.cloudflare.com) and log in to the control panel
2. In the large left menu, select "Workers & Pages"
3. Register in "Workers & Pages" by choosing a Free tariff
4. If you do everything right, you will be redirected to a page where you can click on the blue "Create application" button
5. On the page that appears, click the blue "Create worker" button
6. Enter the desired name for the subdomain and click the blue "Deploy" button
7. If everything went well, then you will have a choice of two buttons "Configure worker" and "Edit code", you need to select "Edit code"
8. In the browser text editor that opens, replace the entire contents of the worker file.js on the contents of the file [CloudWorker.js](https://github.com/ilyhalight/voice-over-translation/blob/master/CloudWorker.js)
9. Save the code using Ctrl +S and click on the blue "Save and deploy" button
10. That's it, now all you have to do is change the code "vot.toil-dump.workers.dev" to your worker's domain