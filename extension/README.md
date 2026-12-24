# MangaX for Chrome and Edge

[ภาษาไทย](README.th.md)

Translates manga, manhwa, manhua and web novels on the page you are reading.
For Chrome or Edge 116 and later, on Mac, Windows and Linux computers. On a phone or tablet, use the [MangaX app](https://redevrx.com/products/mangax).

**[Download MangaX 0.6.5 (zip, 59 MB)](https://github.com/redevrx/mangax-desktop/releases/download/extension-v0.6.5/mangax-chrome-0.6.5.zip)**

It is not in the Chrome Web Store, so you add it by hand once. It takes about two minutes. Download it only from this page.

## Install

1. **Unzip the file** and move the folder somewhere it can stay, such as Documents. Name it `MangaX`.
   Chrome runs the extension from this folder: if you delete or move it, MangaX stops working.
   On Windows, right-click the zip and choose **Extract All**. Opening the zip is not enough.
2. **Open the extensions page:** type `chrome://extensions` in the address bar and press Enter. In Edge it is `edge://extensions`.
3. **Turn on Developer mode**, top right in Chrome, in the left side panel in Edge. Leave it on: Chrome can switch the extension off without it.
4. **Click Load unpacked** and choose the `MangaX` folder, the one with `manifest.json` inside.

   ![Developer mode at the top right, Load unpacked at the top left](images/developer-mode.png)

5. **MangaX appears in the list.** To keep its button in view, click the puzzle icon by the address bar, then the pin next to MangaX.

   <img src="images/installed.png" width="435" alt="MangaX in the list of extensions">

## Use

<img src="images/popup-en.png" width="300" align="right" alt="The MangaX menu">

1. Open a chapter, then click the MangaX button.
2. Sign in with the email and password of your MangaX account. If you joined with Google or Apple, first create a password in the MangaX app: Settings, Account, Create password.
3. Choose the languages and click **Translate this page**. The first time, Chrome asks whether MangaX may read the sites you visit. It needs this to load the pictures of a chapter.
4. Scroll on. The next pages are translated as you reach them.

Also in the menu:

- **Capture an area** translates the part of the screen you draw a box around. The shortcut is Alt+Shift+X.
- **Translate whole chapter** goes through the chapter from start to end.
- **Novel** translates the text of a web novel.
- **Block ads on this site** stops ads and pop-ups on the site you are on.

Translating uses the tokens of your MangaX account. The menu shows how many are left.

<br clear="both">

## Update

The extension does not update itself. From 0.6.6 its menu tells you when a new version is out. Then:

1. [Download the new version](https://github.com/redevrx/mangax-desktop/releases/download/extension-v0.6.5/mangax-chrome-0.6.5.zip) and unzip it.
2. Delete what is inside your `MangaX` folder and put the new files there. Keep the same folder in the same place, so you stay signed in.
3. On the extensions page, click the round arrow on the MangaX card.
4. Reload the pages you had open.

## If something is wrong

| What you see | What to do |
|---|---|
| "Manifest file is missing or unreadable" | You chose the wrong folder. Choose the one with `manifest.json` directly inside. |
| MangaX is gone or switched off after a restart | Check that the folder is still in its place and that Developer mode is on. |
| "Turn off developer mode extensions" | Chrome shows this for anything installed by hand. Close the message. |
| Nothing is translated | Reload the page, then click **Translate this page** again. |
| "Developer mode" cannot be turned on | The computer is managed by a school or company, which does not allow it. |

## Remove

Click **Remove** on the MangaX card, then delete the folder.

## Privacy

Pictures are read on your computer. The text found in them is sent to MangaX to be translated. In Novel mode, the text around where you are reading is sent. Once a day, when you open the menu, it asks GitHub whether a newer version is out; nothing about you or your pages is sent. See the [privacy policy](https://redevrx.com/privacy).
