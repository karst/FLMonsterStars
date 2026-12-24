[Download latest version](https://github.com/karst/FLMonsterStars/releases)

# FLMonsterStars
This project tries to create the Monstercat Star visualizer, slight artistic liberties. Soda Visualizer as a bonus.

Project requires FL 2026.2+

Example video for V1: https://youtu.be/OdUTxpkIE5c

<img width="1920" height="1080" alt="Soda" src="https://github.com/user-attachments/assets/f0e29d09-963c-4a8f-ba2a-63f1aa4236f3" />
<img width="1920" height="1080" alt="Stars" src="https://github.com/user-attachments/assets/fae4aaae-1439-4584-932f-1f5f0e461d76" />


## How to install

Drop everything inside the `ZGameEditor custom plugins` folder in the FL Studio install location folder under its plugins: For example
`C:\Program Files\Image-Line\FL Studio 2026\Plugins\Fruity\ZGameEditor Visualizer\Effects`

Load the project and you should be good to go.

## Edit the project to fit your song
- Replace `Music` in the playlist with your own song. Make sure you have your song on Mixer track 1.
- Move the end card automations to end __exactly__ 20 seconds before the ending of the video (This allows for YouTube's end cards to fit in). These are all the automations located on bar 113 to 125 in current project file.
- Edit `Channel.png`, `Artist.png` and `Cover.jpg` to your liking. Make sure they are square, resolution does not matter. `Channel.png` is the channel logo on a transparent background. This is to allow for genre colours behind it.
- Go to ZGameEditor in Mixer track 1, click the `Add content` tab. And go to `Text`. Replace each line with your song's details. If it doesn't have extra text, replace the `(FEAT. LOOPHOOF)` text with `EXTRA TEXT`.  
Select the amount of lines by enabling `2 Lines` or `3 Lines` in the Playlist. Only select one at a time.
- Move the appropriate genre RGB colours from before the `Start` to Start. Duplicate the automations by holding `Shift` while dragging. __ADVANCED:__ You can switch between genres by moving other automation pieces to where it should switch genres. You can merge the automations for each colour by pressing `CTRL+G`. Edit the curve the way you want.
- Select what version of background you want. Only select one at a time. `Stars` for Monstercat Stars, `Fizzualizer` for Monstercat Soda and `On Fire` for a mashup between the two. 

You are now ready to render your song.

### Making a YouTube Thumbnail
When completing editing your profile and rendering you can make a YouTube Thumbnail.
- Select `Thumbnail 2 Lines` or `Thumbnail 3 Lines` in the playlist depending on what you selected in your edit. Make sure to disable `2 Lines` and `3 Lines` or this will be under it.
- Go into ZGameEditor in Mixer track 1, click the `Main` tab and scroll to `Thumbnail TT` (Listed as a MontserratText). Adjust the `Size` slider to your liking to fit your artist name. Monstercat's thumbnails have the text as big as possible to fit on screen, while not touching the line under it.
- Right click anywhere in the ZGameEditor window (not on sliders) and click `Save still image` and select your prefered Thumbnail resolution. 1920x1080 is usually already overkill. Make sure you are playing the track while taking this still image. Repeat this step until you have the visualizer in a point where you like it.

## Accuracy after rendering

There's an offset while rendering your song. For 4K this is a delay of about 0.39ms, for 1080p about 0.233ms.  
You can fix this by doing the following.  
On Windows:   
Skip step 1 & 2 this if you have FFmpeg already installed  
Step 1: Open powershell and run `winget install ffmpeg`  
Step 2: Restart powershell.  
Step 3: Run command `ffmpeg -i "input.mp4" -itsoffset 0.39 -i "input.mp4" -map 0:v -map 1:a -c copy -shortest "output.mp4"`  
Edit `input.mp4`, the offset `0.39` and `output.mp4` to your necessary details, output can be the same as the input. It will just overwrite the existing render.  
  
