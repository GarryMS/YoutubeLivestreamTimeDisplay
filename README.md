# Youtube Livestream Time Display

Youtube Livestream Time Display is a lightweight Chrome extension that adds a clear elapsed-time display to YouTube livestreams. When you open a live video, the extension detects the YouTube player and places a `HH:MM:SS` timestamp beside the native player controls, making it easier to reference moments during a livestream like clippers want to note down a funny part, or timestampers listing out songs and time on karaoke stream 

![YT Live Timestamp Helper screenshot](./YoutubeLivestreamTimeDisplayScreenshot.png)

In the image, the stream is at 01:03:19 and displayed clearly. No need to drag back to the start of the strream to see "how long ago was it". 

- Automatically enables on livestreams and removes itself on non-live videos.
- Runs only on `www.youtube.com` pages.


## Installation

This extension is installed as an unpacked browser extension.

1. Download or clone this project to your computer (SCroll up and click on the big green "<> Code" button, then click Downlaod ZIP)
2. Open Google Chrome and go to `chrome://extensions/`.
3. Turn on **Developer mode** in the top-right corner.
4. Click **Load unpacked**.
5. Select the project folder that contains `manifest.json`.
6. Open a YouTube livestream and the timestamp will appear in the video controls.

For other browser, there are similar to install "unpacked browser extension", you can consult Google or any Chat AI.

## Permissions

The extension requests access to `www.youtube.com` so it can add the timestamp display to YouTube video pages. It does not collect, store, or send user data.
