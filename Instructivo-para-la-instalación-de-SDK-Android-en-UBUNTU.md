# Instructivo para la instalación de SDK Android en UBUNTU

## Instalar Oracle JDK 8
```bash
# Add Oracle's PPA, then update your package repository
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update

# Installing the Oracle JDK
# Oracle JDK 6, 7 or 8
sudo apt-get install oracle-java6-installer
sudo apt-get install oracle-java7-installer
sudo apt-get install oracle-java8-installer

# Managing Java
sudo update-alternatives --config java

# Managing other Java Command
sudo update-alternatives --config <javac or javadoc or javasigner>

# Setting the JAVA_HOME Environment Variable
sudo nano /etc/environment
JAVA_HOME="/usr/lib/jvm/java-8-oracle"
source /etc/environment
echo $JAVA_HOME
```

## Instalar SDK Android 8.0
```bash
export SDK_URL="https://dl.google.com/android/repository/sdk-tools-linux-3859397.zip"
export ANDROID_HOME="/usr/local/android-sdk"
export ANDROID_VERSION=28
export ANDROID_BUILD_TOOLS_VERSION=27.0.3

# Download Android SDK
mkdir "$ANDROID_HOME" .android
cd "$ANDROID_HOME"
curl -o sdk.zip $SDK_URL
unzip sdk.zip
rm sdk.zip
yes | $ANDROID_HOME/tools/bin/sdkmanager —licenses

# Install Android Build Tool and Libraries
$ANDROID_HOME/tools/bin/sdkmanager —update
$ANDROID_HOME/tools/bin/sdkmanager "build-tools;${ANDROID_BUILD_TOOLS_VERSION}" "platforms;android-${ANDROID_VERSION}" "platform-tools"

# Install Build Essentials
apt-get update && apt-get install build-essential -y && apt-get install file -y && apt-get install apt-utils -y
```

## Crear e Iniciar un Dispositivo
ARM emulator is host machine independent, can run anywhere - Linux, macOS, VM and etc. While the performance is a bit poor. On the contrary, x86 emulator requires KVM, which means only runnable on Linux.

```bash
# Check available emulator system images from remote SDK repository
cd $ANDROID_HOME/tools/bin
./sdkmanager --list —verbose
# Download emulator system images from remote SDK repository
./sdkmanager "system-images;android-25;google_apis;x86"
# Create a new Android Virtual Device
echo "no" | ./avdmanager create avd --force -n <emulator_name> -k "system-images;android-25;google_apis;x86"
# List existing Android Virtual Devices
./avdmanager list avd

# Launch emulator
cd $ANDROID_HOME/emulator
export LD_LIBRARY_PATH="$ANDROID_HOME/emulator/lib64/qt/lib"
./emulator64-x86 -avd <emulator_name> -noaudio -no-boot-anim -no-window -accel on -verbose
# Check the virtual device status
adb devices
```

```bash
# List Emulators :: Mac
emulator -list-avds. 
# Nexus_5_API_26_Oreo
/Users/farruza/Library/Android/sdk/tools/emulator -avd Nexus_5_API_26_Oreo -netdelay none -netspeed full

# Herramienta para capturar estructura de interfaces
/Users/farruza/Library/Android/sdk/tools/bin/uiautomatorviewer
```

### Fuentes consultadas:
https://medium.com/@AndreSand/building-android-with-docker-8dbf717f54d4

https://hub.docker.com/r/thyrlian/android-sdk-vnc/