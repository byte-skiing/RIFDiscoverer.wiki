To make RIFDiscoverer work as intended, you need to install the following dependencies:

- Java Development Kit (8u261)
- Android Source Development Kit
- Genymotion Android Emulator

In order to make sure you have the right version for each dependency, we prepared the following tutorial.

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