### Install required software

```
sudo apt update && sudo apt install gtk-recordmydesktop ffmpeg
```

### Record your screen

1. From a terminal launch `gtk-recordmydesktop`
1. [optional] Click on "Select Window" to select only a specific window or an area of your screen to record (if you are on dual-screen mode for example you may need this)
1. [optional] If you want to record audio, be sure to tick the checkbox near "Sound Quality" 
1. [optional] Click on "Save As" and select where your video will be saved. Default is `out.ogv`
1. Click "Record". The `gtk-recordmydesktop`'s window will minimize and start recording.
1. To stop recording, click on the red square on the Ubuntu's toolbar on the top of your screen and select "Stop". Wait until the enconding is complete.

### Convert your file to mp4 format

1. Open a terminal in the directory (likely just your home directory `~`) where your recorder file (e.g. `out.ogv`) is.
1. run `ffmpeg -i out.ogv -strict -2 out.mp4` to convert it (to encode it into a smaller file!), you can also reduce the resolution to keep the size of the video even smaller: e.g. `ffmpeg -i out.ogv -strict -2 -vf scale=1280:-1 out.mp4`, which will scale the video to a width of 1280 pixels (that should be plenty for your purpose).
1. Check the file `out.mp4` looks the way you want it
1. It's then `out.mp4` that you will submit

Another alternative, both on Windows and on Ubuntu is using VLC, as described here:  https://www.vlchelp.com/convert-video-format/