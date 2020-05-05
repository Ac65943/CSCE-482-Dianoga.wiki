### Django Basics
The outer datasite/ is the root directory.

manage.py is the command-line utility that lets you interact with the Django project in various ways.

The inner datasite/ is the directory contains the actual Python package for the project.

datasite/__init__.py is the empty file that tells Python that this directory should be considered a Python package.

datasite/settings.py contains the settings or configurations for the Django project.

datasite/urls.py contains the URL declarations for Django project.

datasite/asgi.py is an entry-point for ASGI-compatible web servers to serve the project.

datasite/wsgi.py is an entry-point for WSGI-compatible web servers to serve the project.

### Build (to sync packages with collaborators)
In order to build the code (if not working) delete the db.sqlite3 file
```bash
python manage.py makemigrations

python manage.py migrate --run-syncdb
```
## Flutter Basics

Use the steps below to get collaborating on the mobile application

### Download
First download the Flutter SDK from the main Flutter development website.

For windows: https://flutter.dev/docs/get-started/install/windows

For macOS: https://flutter.dev/docs/get-started/install/macos

For linux: https://flutter.dev/docs/get-started/install/linux

Follow the website instructions on how to add the path to your local machine.

Download Android Studio from https://developer.android.com/studio and follow the flutter instructions on the setup for Android Studio.

### Set up on Android
In order to run the Flutter app on an Android device:
1. Enable Developer options on your device
2. Window devices must install the Google USB Driver from https://developer.android.com/studio/run/win-usb.
3. Must plug in the device to your local machine.
3. Run **flutter devices** in terminal or command prompt.

### Set up on Local Machine
For testing and running a Flutter app on your local machine using an Android emulator.
1. Enable VM acceleration. Instructions on enabling on different platforms are at https://developer.android.com/studio/run/emulator-acceleration.
2. Launch **Android Studio > Tools > AVD Manager** and select **Create Virtual Device**. For device definition select Pixel XL and then click **Next**. For the system image select **Q** and click **Next**.
3. Under Emulated Performance, select **Hardware- GLES 2.0** to enable hardware acceleration.
4. Verify the settings and click **Finish**.
5. In the AVD Manager, click **Run**.

### Working on project
When pulling the project, within the recycle folder type the following command in the command prompt or terminal:
```
flutter packages get
```

Run the project with the command while running the emulator or device
```
flutter devices
```