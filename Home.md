### Welcome to the 9000ED wiki!

Here are the comments for the versions, each with DESIGN, DEVELOPMENT, REQUIREMENTS and TODO.

Note that the source code for version 0.1 has been deleted.

All comments, help and advice are of course welcome.


**Version 0.4**

DESIGN:

Making a positive out of a negative. The Nikon 9000ED only makes 16-bit 
3-color or 1-color scans. Code is needed to invert a scan of a negative 
to a positive. In the case of a color-negative it is first necessary to 
do a white-point, then invert. Color-negative film is made for paper 
copies which are more sensitive to blue light, hence the red/orange 
tint of color-negative film that has to be removed.

REQUIREMENTS:

A Nikon Super CoolScan 9000 ED Film Scanner. A FH-869S Brownie Strip Film 
holder. A filmstrip of three 6x6 cm images.

lsscsi must be installed (sudo apt install lsscsi).

convert must be installed (sudo apt install imagemagick-6.q16).

DEVELOPMENT:

Completed the full implementation of color negative and BW scans.
Making 8-bit output.

Screen shot of Scan 0.4 [here](https://www.minpic.net/i/b4iu/1iczuk).

TODO:

The main concern now is to make the scan as fast as the Nikon driver. This 
likely means implementing 3-line scan for 4000 dpi. Contrast for scanned
images also needs tweeking. In theory all one needs is the basic raw 16-bit
scan of the Nikon 9000ED. The rest, even gamma, can be done in an advanced
image editor like GIMP or Photoshop. I have been surprised at how much 
client-side development is needed to automate gamma, white-point, inverting 
and contrast. 


**Version 0.3**

DESIGN:

The first design of the final GUI with a menu bar, a tool bar and internal 
frames.

The whole work flow from thumbs to a final 8964x8964 scan is now in place.


REQUIREMENTS:

*** WARNING: Do not use this software unless the requirements are met ***

A Nikon Super CoolScan 9000 ED Film Scanner. A FH-869S Brownie Strip Film 
holder. A filmstrip of three 6x6 cm color positive images.

lsscsi must be installed (sudo apt install lsscsi).

convert must be installed (sudo apt install imagemagick-6.q16).
 

DEVELOPMENT:

Improved splitting functionality including calculation of base black. 
New calculation of gamma. The whole development of the JAVA GUI including 
a customized menu bar. Full scan functionality including an exposure 
value (EV) calculation based on the preview. Saving the scanned TIFF file.


TODO:

Manual adjustment of offset.
Manual adjustment of exposure value.
Implement 8-bit scans.
Implement BW and color negative scans.
Work with the contrast functionality (image processing).
Make scans with different dpi.
Improve scaling and scrolling of the scan.


**Version 0.2**

DESIGN:

The core functionality of the driver is now in place.

Thumbnails from the film strip can be made. A single thumbnail can 
be selected and a 1494 x 1494 scan (preview) made.

The GUI now consists of three thumbnail panels, a panel for the preview, 
a log window and buttons to activate the scanning. For the moment the 
contrast functionality is separated from the scanning functionality.


REQUIREMENTS:

A FH-869S Brownie Strip Film holder. A filmstrip of three 6x6 color 
positive images.

lsscsi must be installed (sudo apt install lsscsi).

convert must be installed (sudo apt install imagemagick-6.q16).
 

DEVELOPMENT:

The ability to scale down a BufferedImage. Modifications to the Split 
logic. The ability to select only one thumb at a time and draw a 
selection indicator. The ability to send the selected offset to a 
C program (preview.c) that does the scanning. The offset is multiplied by 
the ratio of the full resolution to the the thumbnail resolution, that is 
4000 / 83 = 48. unitready.c is used to spin for scanner ready status.


TODO:

The next main task is to implement full 8964 x 8964 scanning. The GUI 
must be expanded to hold the generated image in a window and you must
be able to save the content of this window as a TIFF file.

3-line scanning must be implemented. More checks that values and offsets 
are legal and within bounds.


**Version 0.1**

DESIGN:

The very first simple GUI, written in JAVA. It is a Apache NetBeans IDE 11.2 project.

The C programs are compiled separately as a Geany project with build command:

gcc -Wall -o "%e" "%f" -lm

The environment is Linux Mint 19.1

The fundamental design decision that JAVA never calls C functions, only executes 
C programs asynchronously. The communication between JAVA and the C programs happen
by arguments to the programs and files/exit-codes/outputs from the programs.


REQUIREMENTS:

A Nikon Super CoolScan 9000 ED Film Scanner with a FH-869S Brownie Strip Film holder.
A filmstrip of three 6x6 (cm) images.

lsscsi must be installed (sudo apt install lsscsi).
convert must be installed (sudo apt install imagemagick-6.q16).
 


DEVELOPMENT:

The ability to asynchronously execute shell commands. The ability to detect 
the Nikon scanner as a Linux device. The ability to make a thumb scan of the 
filmstrip and split it into 3 separate images based on the unexposed film 
between the individual images. The ability to read and view TIFF files in JAVA.


TODO:

Spin until scanner warm-up time done (UNIT READY).
