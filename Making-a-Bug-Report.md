## There is something wrong with the Extension (Not Lyrics)
Anything could go wrong with the Beautiful Lyrics extension; the Dynamic Background covering the whole page, Fullscreen never loading anything, the buttons not appearing, the Extension itself not loading, and etc.

**The FIRST thing you want to do, is to make sure that Spotify, Spicetify, AND Marketplace are ALL UPDATED**. Beautiful Lyrics ALWAYS works best when it's on the newest version of everything, and there is little tolerance for backwards compatibility for older Spotify versions (this is because of how often Spotify changes internally).

IF, all of that is up to date, you should then make a Bug Report.

### What does my Bug Report need?
Your bug report needs these items:
1. The country you are from (Spotify doesn't work in some countries, and my extension has issues with VPNs, this is IMPORTANT)
2. Spotify/Spicetify Version
3. Spotify HTML/CSS files when the Issue is **ACTIVELY** happening
4. Screenshot of the entire Console

If your Bug Report **DOES NOT** have these items, it will be deleted. This is temporary, there will be an update in the near future where all of this will be simplified and will only require you clicking a button.<br>
**Let's cover how to get each one**:

### How to get your Spotify/Spicetify Version
Getting your Spotify/Spicetify version is super simple, but it differs dependent on which operating-system you are on, this is how for each one:
- **Windows**
    - Click the three-dots in the top-left, then go to "Help" -> "About Spotify"
- **MacOS**/**Linux**
    - Click the "Spotify" text in the top-left next to the Apple Logo, then go click "About Spotify"

Once you've done that it'll popup a little window with a copy button that you can use.
Add this information to your Beautiful Lyrics Bug Report

### How to open Developer Tools
This is needed for step 2 and 3, it's really simple so let's get into it.

First, you need to run the command:
```
spicetify apply enable-devtools
```
This will relaunch Spotify with the Developer Tools activated; but, you won't notice anything just yet, we still have to open them.

There are two ways to open the Developer Tools:
1. Right click on any empty space that doesn't show the Spotify menu, once that menu popups click "Inspect".
2. Depends on the operating-system:
    - **Windows**: Click the three-dots in the top-left, then go to "Develop" -> "Developer Tools"
    - **MacOS/Linux**: Click the "Develop" option at the top, then click "Developer Tools"

### Getting your Spotify HTML/CSS Files
These files help me emulate what you were experiencing at that exact moment and allows me to fix your problem easily and quickly. <br>
**ONLY GET THESE FILES WHEN THE ISSUE IS HAPPENING, IF THE ISSUE IS NOT HAPPENING AT THE TIME YOU GET THESE FILES, THEY WILL BE OF NO USE TO ME**

#### Getting the HTML File
For the HTML file, you want to be in the "Elements" tab of the "Developer Tools" window. You then want to click on the HTML element at the very top of that Explorer Window so that it becomes selected:<br>
![image](https://github.com/surfbryce/beautiful-lyrics/assets/80861823/d9f22127-6d90-4ef2-995c-33ca66d916b1)

Once it is selected, you then want to right-click on it, then go to "Copy" -> "Copy Element":<br>
<img width="722" alt="image" src="https://github.com/surfbryce/beautiful-lyrics/assets/80861823/f059c7c3-56ba-4cb6-9ca0-3f1de8861f1b">

Once you've copied the "HTML" Element, create a new text-file called "Spotify.html" and paste what you just copied into that text-file and save.

#### Getting the CSS File
Now for your CSS file, it's a little easier, you want to be in the "Source" tab of the "Developer Tools" window:<br>
<img width="832" alt="image" src="https://github.com/surfbryce/beautiful-lyrics/assets/80861823/2620ca03-3441-48b2-b65d-9c7dd67f58bf">

Then, you want to find the "xpui.css" files in the side-panel and select it; it should be located in the "xpui.app.spotify.com" directory:<br>
<img width="334" alt="image" src="https://github.com/surfbryce/beautiful-lyrics/assets/80861823/95755dbb-4fde-4025-99c8-28743e0d5db5">

Once selected, right click it, and then click on "Save As", save the file as "Spotify.css":<br>
<img width="296" alt="image" src="https://github.com/surfbryce/beautiful-lyrics/assets/80861823/e00d244d-943c-44c9-b3a9-0c55349ff639">

#### What to do with the HTML/CSS File?
Attach these files to your Beautiful Lyrics Bug Report on GitHub, they'll be downloadable after that for me (or others) to inspect and find out what is going wrong

### Screenshotting the Developer Console
This allows me to see if there are any obvious errors from Beautiful Lyrics that can be fixed. In combination with the HTML/CSS Files, this is extremely powerful to me.

**With the "Developer Tools" Window still open** we need to go to the "Console" tab:<br>
<img width="593" alt="image" src="https://github.com/surfbryce/beautiful-lyrics/assets/80861823/aee11ac0-6386-4dc3-817c-f6e755687daf">

Once we are there, the rest is rather simple, you just need to screenshot the entire console. **THE CONSOLE MIGHT HAVE TOO MANY THINGS AND WILL HAVE TO BE SCROLLED, TAKE A SCREENSHOT OF EVERYTHING IN THE CONSOLE!**

Once you have all the screenshots of the Developer Console, add them to your Beautiful Lyrics bug-report.

## Song Lyrics are Missing, are Incorrect, or aren't the best Synced Version
### Quick Catchup
If you read [the page on how Beautiful Lyrics gets its Lyrics](https://github.com/surfbryce/beautiful-lyrics/wiki/How-Does-It-Work%3F#how-does-the-lyrics-service-work), you'll know that it runs off an algorithm that *tries* its best to find Lyrics for the song you are listening to. Unfortunately, sometimes it'll try and not do very well, this is the nature of an algorithm.

### So, how do I report this?
Well, it depends on what your specific issue is, here's what you should do for each possible issue:
- **Song is Missing Lyrics**
    - Label your bug-report with the "Missing Lyrics" tag
    - IF you have multiple songs you want to report, have the title mention that there are multiple songs without lyrics, and then put all the song names and who they are by in a list. Each list item should be in this format: "X. Song Name // Song Artists"
    - IF you just have one song, put the song name and artist in the Bug Report Title, it should be in this format: "Song Name // Song Artists"
- **Song has Incorrect Lyrics**
    - Label your bug-report with the "Incorrect Lyrics" tag
    - IF you have multiple songs you want to report, have the title mention that there are multiple songs with incorrect lyrics. For the contents of your bug-report, you should list every song by their name and who it is by ("Song Name // Song Artists"), with every song also linking to what the lyrics *SHOULD* be
    - IF you just have one song, put the song name and artist in the Bug Report Title ("Song Name // Song Artists") and then for the contents of your bug-report, link to what the lyrics *SHOULD* be
- **Song doesn't have the Best Synced Version**
    - **FIRST, for any song you want to report, check Musixmatch and check to see if the Sync Type is better than Beautiful Lyrics.**
    - IF it is, then label your bug-report with the "Improve Lyric Sync" tag
    - IF you have multiple songs you want to report, have the title mention that there are multiple songs with worse synced versions that Musixmatch, for the contents of your bug-report, list them by their song name and who it is by ("Song Name // Song Artists")
    - IF you have just one song, make the bug-report title the song name and the artists who made it ("Song Name // Song Artists")