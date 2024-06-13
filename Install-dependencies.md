To make RIFDiscoverer work as intended, you need to install the following dependencies:

- Genymotion Android Emulator
- Java Development Kit (8u261)
- Android Source Development Kit

In order to make sure you have the right version for each dependency, we prepared the following tutorial.

# Genymotion Android Emulator

RIFDiscoverer uses Genymotion Android Emulator with a custom made virtual device image, that support instrumented tests.

## Android Emulator

1. Download [Genymotion Emulator](https://drive.google.com/file/d/1OvgI9gJIBhvAbZTYxL4nM_dJg-DAh3ED/view?usp=drive_link)
2. Extract the contents of the zip file and move extracted files to `/opt/genymobile`.

With that, your Genymotion Emulator should be installed. But we still need the emulator images that support our instrumented tests.

## Device Image

1. Create and login to the following user in you machine:
```
user: testuser
password: testuser
```
2. Create the folder `/home/testuser/.Genymobile`
3. Download our [Genymobiles](https://drive.google.com/file/d/1Afgd1UvGYT5TQvcQuXgkP9DDk0vQCb3x/view?usp=drive_link)
4. Copy the contents of GenymobileImages to `.Genymobile`

After that, use the following commands to test if emulator and images were installed correctly:
````
cd /opt/genymobile/genymotion # Go to Genymotion folder
./genyshell -c "devices list" # List all available virtual devices
./player --vm-name "Samsung A50" # Start emulator with installed image
````

# Java Development Kit

Download the [JDK (8u261)](https://drive.google.com/file/d/1PbsC3sW7ohYTB4aUEyaspE3b5xVbfAts/view?usp=drive_link
) and extract it's contents in a folder of your preference. For this example, we extracted the contents at `~/Downloads/Java`.

After that, use the following commands to add variables to you OS path.
```
export JAVA_HOME="~/Downloads/Java/jdk-8.0_261/"
export PATH="$PATH:$JAVA_HOME:$JAVA_HOME/bin"
```

To make these variables permanent, in Linux distros and MacOS, you can also add them to your `.bashrc` or `.zshrc` file. In order to make sure the variables are set, close your terminal and reopen. After that, type `echo $JAVA_HOME` and we expect the path to be set.

# Android Source Development Kit

Download [Android SDK](https://drive.google.com/file/d/1KwvegqunrO_x1-CXSz2C_quzXAuXukId/view?usp=drive_link) and extract it's contents in a folder that you choose. Type the following commands in your terminal to add these variables to your OS path.

```
export PATH="$PATH:~/Downloads/Android/Sdk/tools/"
export PATH="$PATH:~/Downloads/Android/Sdk/tools/bin/"
export PATH="$PATH:~/Downloads/Android/Sdk/platform-tools/"
export PATH="$PATH:~/Downloads/Android/Sdk/build-tools/29.0.3/"
export ANDROID_HOME="~/Downloads/Android/Sdk/"
```

