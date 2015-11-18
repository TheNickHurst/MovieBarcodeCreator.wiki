Windows FFMpeg Install Guide
============================

If you've installed MovieBarCodeCreator on Windows and encounter and error that says:

    ERROR: Could not start FFmpeg process. Please make sure you have FFmpeg installed before running.

This means MovieBarCode can't find FFmpeg, and that's how it chops up the video file into frames. If you haven't already downloaded FFmpeg, go [here](http://ffmpeg.zeranoe.com/builds/) and download the FFmpeg 32 bit or 64 bit **Static** build for your system. Unzip the 7zip file that was created.

Create a new folder called ffmpeg in the C:\ directory. And from the unzipped folder from your download, there will be a directory inside called bin. Copy the bin directory into your newly created C:\ffmpeg directory.

Lastly, we need to add ffmpeg to your PATH variable so Windows knows where to find it. Open up the start menu, and right click on Computer and select Properties. From there on the left side of the Window there will be an option for "Advanced system settings" and select that.

From the advanced tab of the system settings window click the "Environment Variables" button. That window should look something like this:

![http://gregzaal.com/ss/inst3.png](http://gregzaal.com/ss/inst3.png)

From there scroll until you see the PATH variable in the system variables section. Select it and click edit. Go all the way to the end and add a `;` if it is not already there. And then type `C:\ffmpeg\bin` and click ok. Then click ok until you're all the way out of all the screens. From there you should be able to run the `moviebarcode` command with no more issues.