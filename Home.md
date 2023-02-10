Welcome to the MyMusicPlayer wiki!


![music-note](https://user-images.githubusercontent.com/42063521/218083482-eace0877-7e00-413f-b720-a79485909075.png)

# MyMusicPlayerRocks

***
MyMusicPlayerRocks is an Mp3 player for Playing mp3s from Android Device. This is the version for Android.

MyMusicPlayerRocks Android is written in Java.

## Build Instructions

***

Production releases of the app are built on travis and released automatically

To build this repository alone for development purposes you can simply import the project into Android Studio and the hard work will be done for you. Note here that instead of opening the project, you have to import it. If you prefer to build without Android Studio you must first set up the Android SDK and then run the command: ./gradlew build from the root directory of the project.

### Libraries Used

***

* [Dexter](https://github.com/Karumi/Dexter) : Dexter is an Android library that simplifies the process of requesting permissions at runtime.

### Features

***

* List all the available songs from Device Internal Storage
* Gives Play ,Pause,Stop,next,previuous,fast forward,fast Rewind options