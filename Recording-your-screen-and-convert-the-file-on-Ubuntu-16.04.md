### Install required software

```
sudo apt install gtk-recordmydesktop ffmpeg
```

### Record your screen

1. From a terminal launch `gtk-recordmydesktop`

2. [optional] Click on "Select Window" to select only a specific window or an area of your screen to record (if you are on dual-screen mode for example you may need this)

3. [optional] If you want to record audio, be sure to tick the checkbox near "Sound Quality" 

3. [optional] Click on "Save As" and select where your video will be saved. Default is `out.ogv`

4. Click "Record". The `gtk-recordmydesktop`'s window will minimize and start recording.

5. To stop recording, click on the red square on the Ubuntu's toolbar on the top of your screen and select "Stop". Wait until the econding is complete.

### Convert your file to mp4 format

1. Open a terminal in the directory where your recorder file (e.g. `out.ogv`) is.

2. run `ffmpeg -i out.ogv -strict -2 out.mp4` to convert it.