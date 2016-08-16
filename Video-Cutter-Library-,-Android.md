## Introduction

This is a library that can be just integrated to your android application to give it a functionality of a video cutter. you can either record a video or choose a video from the gallery of the android device. after that you can trim the video by this library. you will get the uri of the video at the end, and you can do whatever you like with the trimmed video. as simple as that.

## How to Use

* Importing the library to your android app-
    1. if you are downloading this library project then add the k4 and lib modules as lib in your android application. and add these as compiling lib to your android application gradle.
    2. if you want to just add the dependency to your application. follow these steps:

       add this your project level gradle-
       
            allprojects {
              repositories {
			...
			maven { url "https://jitpack.io" }
              }
            }

        add this to your application level gradle-

            dependencies {
	        compile 'com.github.sagarnayak:VideoCutter:1.0'
            }

* when you want to trim a video in your android application you have three options:
    1. give options to user to choose from record a video or choose from gallery.
    2. directly go to gallery to choose a video.
    3. directly go to record a video.
    4. internally pass a uri to the library to trim the video.

* The default max video duration can be trimmed is 10 seconds. you can change it in your application.

* To start the library start the activity a startActivityForResult(). and below is a format.

       g