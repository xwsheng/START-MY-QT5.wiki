1、在Raspberry Pi3编译运行QT5.8：有价值的参考：http://www.tal.org/building_qt_5_for_raspberrypi_jessie。

2、Raspberry pi3上安装qt版本是基于QT5.3.2和QTCreator3.2.1，其最大的问题是图形程序必须在X11界面下运行，否则会出现错误。其主要原因就是Raspberry上EGLFS运行不正常。直接安装最新的QT源码直接编译即可解决此问题。

3、最新QT-Sources下载：download.qt.io，可找到最快镜像服务器下载。

4、编译行值得学习下：../qt-everywhere-opensource-src-5.8.0/configure -v -opengl es2 -eglfs -no-gtk -device linux-rasp-pi-g++ \
-device-option CROSS_COMPILE=/usr/bin/ -opensource -confirm-license -reduce-exports \
-force-pkg-config -nomake examples -no-compile-examples -skip qtwayland -skip qtwebengine -release \
-qt-pcre -ssl -evdev -system-freetype -fontconfig -glib -prefix /opt/Qt5.8

5、这行-skip qtwebengine，就是不安装qtwebengine，如果你后续还想安装QTCreator，这个选项不能skip。* 