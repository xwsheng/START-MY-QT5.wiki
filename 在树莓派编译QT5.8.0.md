参考网址：http://www.tal.org/building_qt_5_for_raspberrypi_jessie

第一步：升级系统：

    sudo apt-get update;

    sudo apt-get upgrade;

第二步：下载QT5.8.0源码：

    wget http://download.qt.io/official_releases/qt/5.8/5.8.0/single/qt-everywhere-opensource-src-5.8.0.tar.xz

    tar xvf qt-everywhere-opensource-src-5.8.0.tar.xz

    mkdir build  &&cd build

第三步：安装QT需要的包：

    sudo apt-get install build-essential libfontconfig1-dev libdbus-1-dev libfreetype6-dev libicu-dev libsqlite3-dev libssl-dev libpng12-dev libjpeg9-dev libglib2.0-dev

第四步：安装可选包：

    sudo apt-get install bluez libbluetooth-dev(蓝牙)

    sudo apt-get install libasound2-dev pulseaudio libpulse-dev libgstreamer0.10-dev libgstreamer-plugins-base1.0-dev

    (多媒体开发audio&gstreamer)

    sudo apt-get install libpq-dev libmariadbclient-dev(数据库支持)

    sudo apt-get install libcups2-dev(cups)

    sudo apt-get install libxkbcommon-dev libwayland-dev(wayland)

第五步：

    ../qt-everywhere-opensource-src-5.8.0/configure -v -opengl es2 -eglfs -no-gtk -device linux-rasp-pi-g++ \

-device-option CROSS_COMPILE=/usr/bin/ -opensource -confirm-license -reduce-exports \

-force-pkg-config -nomake examples -no-compile-examples -skip qtwayland -skip qtwebengine -release \

-qt-pcre -ssl -evdev -system-freetype -fontconfig -glib -prefix /opt/Qt5.8

请确认会出现下面提示：

QPA backends:

  DirectFB ............................... no

  EGLFS .................................. yes

  EGLFS details:

...
    EGLFS Rasberry Pi .................... yes

正式configure：

../qt-everywhere-opensource-src-5.8.0/configure -v -opengl es2 -eglfs -no-gtk -device linux-rasp-pi-g++ \

-device-option CROSS_COMPILE=/usr/bin/ -opensource -confirm-license -reduce-exports \

-force-pkg-config -nomake examples -no-compile-examples -skip qtwayland -skip qtwebengine -release \

-qt-pcre -ssl -evdev -system-freetype -fontconfig -glib -sysroot / -prefix /opt/Qt5.8 -recheck

第六步：make -j4(几核选几）

sudo make install


完工：

qmake在这：/opt/Qt5.8/bin/qmake
