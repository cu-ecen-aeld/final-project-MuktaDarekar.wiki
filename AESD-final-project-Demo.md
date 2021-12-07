# Overview
This page provides an overview of Mukta's contribution to the AESD Final Project - Image capture, transfer and display using socket communication between two raspberry-pi. This covers server end of operation in above mentioned project.
* Build Yocto image for Raspberry-Pi 4
* Added camera support packages
* Added meta layer with C code written to capture different formats of images
* Added image magick package to use mogrify and convert applications to compress captured image into jpg format
* Added Ethernet, Wifi and SSH support
* Wrote Server end socket communication code to establish successful communication with client as shown in below system flow

## System Flow
![system socket communication flow](https://github.com/cu-ecen-aeld/final-project-MuktaDarekar/blob/master/system%20flow.png)

# Video Outline
[Mukta Darekar AESD final project Demo](https://youtu.be/BBmAhyptJMM)

## This video demonstrates:
* Explains about Hardware setup used along with respective software requirements
* Explains Raspberry-Pi 4 usage and Yocto image build for it
* Explains about Camera used (Logitech C270) and addition of required packages and code written for the same
* Socket communication establishment with client device
* Capturing and compressing of image on the basis of command received from client
* Above mentioned system flow in operation
* Sending image over socket communication  

# Challenges
My most difficult challenge when implementing this project were:
* Getting camera working with Raspbery Pi on Yocto build system.
* Writing code as to capture single image only when called and turning ON camera device for that.
* Writing code for sending image over socket communication and establishing successful communication with client. 
* Major challenge was to start aesdsocket.c in init script itself, so on power on aesdsocket program will start on its own. Tried a lot, but unable to achieve it. 

# Lessons Learned
The most important topics I learned from this project were:
* For interfacing Camera on Raspberry Pi - I learned about different support packages that I need to add in Yocto image through various online resourses.
* For working on images on Yocto build - I learned about various applications available in openembbeded library that I can make use of, for example, imagemagick, fbv, fbgrab, ffmpeg, gstremer, etc.
* Learned that while adding above packages some of them require commercial license support to be added into yocto image.
* Learned that all the various software's we used are continuously updating. While building yocto image faced issue that DISTRO_FEATURES_append gave error and when searched online, found source saying [new syntax migration](https://patchwork.openembedded.org/patch/180049/) telling to use DISTRO_FEATURES:append instead which built image successfully.
* Even though already covered in assignment, I learned actual use and benefits of using exec() or system() functions which can call any program or script that I need in my code. I used this to get my capture code working on reception of capture command from client. Also to compress image using mogrify within my socket communication code.
* Vishnu and I both learned that syslog can be a life saver when debugging socket communication. So need to provide at each step where code might get stuck or give unexpected results.
* Working on Yocto build system at start felt like a big challenge. Faced lot of blockages while building first image. To understand how to add any new code or package. But now it seems more easier to add new layers once understood the way to implement it.