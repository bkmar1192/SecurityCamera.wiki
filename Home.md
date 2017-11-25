
# Security Camera
## Plugin for Indigo to view and control security cameras

***

## Security Camera Overview

This plugin is designed to be used for security cameras that provide access to a refreshing image file.  The refreshing image file can then be used on control pages.  Features Include:

Capture images from an ip based security camera.
* Rotate image orientation.
* Set image size (retains original image dimensions).
* Adjust image quality (contrast, brightness, sharpness).
* Change the jpeg image quality.
_Note: Security Camera will only work with cameras that provide access to a refreshing still image file.  It will not work with video files._

Record video clips.
* Save a 30 second recording of a triggered camera.
* Replay clips to a refreshing image file for display on a control page.
* Pause recordings and advance or reverse frame by frame.

Detect motion of a camera, usable as a trigger for other actions.
* Detect movements boundaries and mark edges.
* Track size and shape of movement area for more precise motion detection.

Capture still images.
* Capture a single snap shot for a particular camera._
* Capture a mosaic image showing the last six captured images on a camera._

## Prerequisites

Security Camera requires the Python Image Library module to be installed (Pillow).  This module is not included in the base install of Python and must be manually installed.  

To install, run the following from the terminal: 

		sudo pip install Pillow

If you have issues with the above command you may need to run:

		sudo -H pip install Pillow

Once Pillow is installed, download the Security Camera plugin found here: https://github.com/bkmar1192/SecurityCamera/.  Then follow the instructions for installing a plugin in Indigo.

## Files

The Security Camera plugin creates several different files that can be used on control pages.  Many of these images are manipulated through running different actions.  

The following directories start in the base directory setup during the plugin configuration.

/Camera Name/CurrentImage.jpg: current refreshing image.  Add to control 
pages as a refreshing image.

/Camera Name/thumb[01 - 10].jpg: Thumbnail images for each of the 10 recordings.

/Camera Name/NotActive.jpg: Default image when a camera is off or unavailable.

/Master1.jpg: An image that will show either the most recent selected master image or the last selected recording.  This is changed through the play recording action and the master image action.

/Master2.jpg: An image that will show the most recent selected master image.  This is changed through the master image action.

/Master3.jpg: An image that will show the last selected recording.  This is changed through the play recording action.

/Master4.jpg: Same as Master1.jpg but can be toggled between a low and high resolution image.

/CarouselImage.jpg: An image that rotates through each of the cameras, switching every 3 seconds.

/CarouselImageLR.jpg: Low resolution version of the carousel

The following directories start in the Snapshot directory setup during the plugin configuration.

/0000[1-9].jpg: Includes the last 9 snapshot images taken via the snapshot action, regardless of which camera is used.  Snapshots are saved via the Snapshot action.

/mosaic.jpg: The most recent mosaic image, regardless of the camera used.  The mosaic is a 2 by 3 grade of the the six most recent images captured from the camera.  Mosaics are saved via the Mosaic action.Initial Setup
Installation

## Plugin Configuration

**Main Directory**:  This is the base directory where all files will be saved.  A directory for each camera (device) will be created in this directory.  You can leave  this at the default location unless you want to store them somewhere else.

**Default Main Directory**: /Library/Application Support/Perceptive Automation/Indigo 7/IndigoWebServer/video

**Snapshot Directory**: This is the directory where snapshots and mosaics are stored (described in Actions section). You can leave this at the default location unless you want to store them somewhere else.

**Default Snapshot Directory**: /Library/Application Support/Perceptive Automation/Indigo 7/IndigoWebServer/video/Snapshots

**Debug**: This will turn on more detailed debugging information.  Turning this on will add 
a lot of messages to your log file so use it sparingly.

### Updating

The Security Camera plugin is stored on GitHub and can be updated through the plugin menu items listed below.

**Check for Updates**: Checks for new versions of the Security Camera plugin on GitHub.

**Update**: Updates the plugin to the most recent version.Device Configuration

## Device Setup

### Main Setup: URL

**Camera Name**: Enter a unique name of the camera.  This name will be used to create a directory in the base directory.  All images and recording for the camera will be stored in this directory.

**Type of Capture**: Select URL to capture an image from a web page created by an ip camera.

**Address**:  Enter the URL that displays a refreshing image of the actual camera that is being accessed.  Include just the URL, do not include the http://.

> Note: Security Camera only works with cameras that provide a url of a refreshing image.  Information about a wide variety of cameras can be found at http://www.ispyconnect.com/sources.aspx.  1. Find your camera brand and click on the link.  2. Look for the camera model with Type equal to JPEG.  3. Click on the model name.  4. A dialog will pop up that will guide you through creating the url.

**Use Digest Authentication**:  Check this box if your camera requires digest authentication to access the image.

**User Name / Password**: Enter your user name and password for the camera.

**Camera Timeout (in seconds)**: Specify the number of  seconds of no new images from the ip camera before it triggers a timeout.  Security Camera attempts to capture a new image every second.  However, some older ip cameras may not respond quickly enough which may trigger an “offline” state.  Increase this number if a ip camera goes off line regularly.

### Main Setup: File

_NOTE: (This feature is currently not working and will be added back in a future release)_

**Type of Capture**: Select Local File to capture an image from a local directory.  This can be used for cameras that can post a file to a local directory (i.e. via FTP) or other capture tools that save files locally. 

**Address**:  Local directory and filename of local image.

**Camera Timeout (in seconds)**: Specify the number of  seconds of no new images from the directory before it triggers a timeout.

### Capture Settings

**Image Rotation**:  Rotates the image if your camera is upside down or sideways.

**Image width and height**: Set the pixel width and height of the final image.  For best results this should be the same as the image size used on the control page.  The original dimensions of the image will be retained by adding a black bar to either the top/bottom or left/right of the final image.

**Image border width**: Enter a number from 1 to 100 to add a border around the image.

**Border Color**: Specify a color for the border.  Available colors are Grey, Black, White, Blue, Red, Green, Yellow, or Purple.

### Image Settings

**Brightness**:  Set the brightness of the final image.

**Contrast**: Set the contrast of the final image.

**Sharpness**:  Set the sharpness of the final image.

**Image Quality**:  The level of the image compression used on the final file.

## Motion Detection

Motion detection looks for changes from one frame to the next.  It will show a  square around the area that has changed.  The color of the squares are based on the size of object detected: yellow = small change, orange = medium change, and red = large change.

### Motion Setup

**Motion**:  Click this to turn motion detection on, uncheck to turn motion detection off.

**Check Motion Sensitivity**: Shows information about the motion detection (these correspond to the motion states listed below)

**Motion Delay Seconds**:  There are two types of motion that can be detected 1) immediate detection - changes every time a frame detects motion 2) a delayed motion that will only detect motion after a set number of seconds.  Enter the number of seconds between registration of motion during delayed motion.

## Actions

**Stop Camera**:  Stop capturing images from the camera.  The camera state will nbc set to off and the offline image will be displayed.

**Start Camera**:  Start capturing images from the camera.

**Toggle Camera**:  Turn the camera from off to on and from on to off.

**Master Camera**:  Switch the Master image to the specified camera (see details in the file section).  This can be used to have a single image on a control page that changes to different cameras based on action or clicking on a link.  This action updates Master Image 1 and Master Image 2.

**Toggle Resolution**:  Switches from a low resolution image to a high resolution image.  Only works with MasterImage4.jpg.  Does not change recording resolution.

**Toggle Motion**: Turn the motion detection from off to on and from on to off.

**Toggle Carousel**: Start/stop the rotation of the carousel cameras.

**Toggle Carousel Loop**:  Start/Stop the auto advance to next camera.

**Next Carousel Camera**:  Manually advance to the next camera.

**Snapshot**:  Saves the current image to series of files in the snapshot directory.   Specify the resolution (Original, High, Medium, Low) in the action configuration.
Saves images as 0000[1-9].jpg.  1 is the most recent, 2 becomes 3, 3 becomes 4, etc. 

**Mosaic**:  Saves current image to the mosaic.jpg in the snapshot directory.  Saves 
only a single image at a time, saving over previous file.

**Record**:  Save the last 30 seconds of images from the camera.  Up to 10 videos per camera can be played back through the Play action.  However, an unlimited number of records can be captured and saved.

**Play**: Play back one of the last 10 recorded videos for a specific camera.  Specify the camera and the recording 1 - 10 in the action configuration.  This actions updates Master Image 1 and Master Image 3.

> Note: Each recoding has an associated state that specifies if the recording has been previously played.  This can be used in control pages to flag new recordings.

**Pause Recording**: Pause the advancement of the currently playing recording.

**Frame Forward**: Advance the recording forward one frame.

**Frame Backward**:  Advance the recording backward one frame.

**Camera Command**: Executes a URL command.  Several cameras can be changed by issuing url commands (rotate, zoom, etc).  Check online and in manuals for specific commands.  

**Delete Old Files**:  Recordings older than the days specified will be moved to an archive folder.  Use this action with a scheduled action to archive old files.  Files will not be deleted so files must be manually deleted.States

## Device States

**Motion On (on/off)**: If motion detection is on or off.

**Motion Detected**:  Set to true when FrameDiff is greater than the Different Frames in Row setting.  Sets to false once the Seconds Until Reset has expired.

**Delayed Motion**:  Motion detected after a delay from the previous motion detection.  i.e. if motion is detected this will stay true until seconds have expired (based on setting in camera configuration).

**Maximum [Area, Height, Width, Portion]**:  the size of the maximum object detected.
* **Area**: Total area in pixels of the largest bounding rectangle around the detected shape.
* **Height**: Height in pixels of the largest bounding rectangle around the detected shape.
* **Width**: Width in pixels of the largest bounding rectangle around the detected shape.
* **Portion**: Size of largest bounding rectangle around the detected shape as a percentage of the overall image size.

**[Horizontal, Square, Vertical] Count**:  Count of the bounding rectangles around the detected shapes:
* **Vertical** = height > width
* **Horizontal** = width > height
* **Square** = width = height

**[Small, Medium, Large] Count**:  Count of the small, medium, and large bounding rectangles around the detected shapes.

**Camera State (on/off)**: State of the camera as determined by the actions: Stop Camera, 
**Start Camera, and Toggle Camera**.  Will show Unavailable if no picture has been captured in 
the last x seconds (determined by the Timeout setting on the camera device).

**Seconds Offline**:  Number of seconds an image has not been captured from the camera.

**Seconds Since Last Recording**:  Number of seconds since the last recording.  When using triggers (i.e. motion sensors) to capture recordings, use RecordSeconds to limit the number of recordings by not creating another recording for a period of time.

**Playing (true/false)**:  If the plugin is playing a recording or paused.  Can be used in play/pause button.

**Recording [01-10]**: List of last 10 recordings - the most recent recording is number 1.  Saves the date and time of the recording.  Can be used on control pages to show the date and time of recent recording.

**New Recording**:  Flag to show if a recoding has been played before,  Can be used in control pages to show which recording have not bee watched.

## Appendix

### Examples

Here is how I have my cameras setup to give an idea of how to use the different images that are produced.

**Main Camera Page**

A: The small view of each camera uses the CurrentImage.jpg file used in each of the specific camera folders.  Clicking on the image runs the Master Image action setting the master image to the specific camera.

B: This refreshes the Master1.jpg image contained in the base folder.  This the currently selected Master Image (changed through the Master Image action referenced above).

C: This shows the recording 1 state (the date and time of the most recent recording).  It is also a link that switches to the detail camera page.

**Detail Cameras Page**



A:  Thumbnail00[1-9].jpg from the camera's image folder.  This represents the last 9 recordings.  Clicking on any one of the recordings changes the Master2.jpg, showing 30 seconds (30 frames) of the most recent recording.

B: This is a refreshing version of Master2.jpg from the base camera folder.  It displays either the MasterImage (if that was the last item selected) or the 20 frames of the last selected recording.

**iPhone Page**


On my iPhone sized screen I use the CarouselImage.jpg found in the base directory.  This cycles through all of my cameras, switching cameras every 4 seconds.  Clicking on the image runs the Pause Carousel action that stops the switching.

**Notification**: I also have a trigger setup that when the cameras detect motion the plugin runs the Mosaic action (2x3 of the last 6 images) that I then text to myself.

