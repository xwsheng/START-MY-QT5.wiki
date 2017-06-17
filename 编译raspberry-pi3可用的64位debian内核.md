参考：https://devsidestory.com/build-a-64-bit-kernel-for-your-raspberry-pi-3/

1、搭建交叉编译环境（ubuntu）

使用虚拟机安装ubuntu，进入命令行模式。运行：

>sudo apt-get update

>sudo apt-get install -y bc build-essential gcc-aarch64-linux-gnu git unzip

2、下载linux内核源码：

>git clone —depth=1 -b rip-4.9.y https://github.com/raspberrypi/linux.git(depyh引导符号是2个“-”)

3、编译内核

编辑Makefile文件：进入linux文件夹，编辑Makefile如下：

VERSION = 4

PATCHLEVEL = 9

SUBLEVEL = 16（这个可能有些不同，略过）

EXTRAVERSION = +bilal

保存后进行编译：

>make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcmrpi3_defconfig

生成.config文件，速度很快。

>make -j 4 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-

根据机器速度，运行时间不等，我花了差不多30分钟。

4、选择linux发行版本

再开一个终端窗口，运行：

>wget -O raspbian.zip https://downloads.raspberrypi.org/raspbian_lite_latest

>unzip raspbian.zip

使用fdisk检查该镜像文件：

>fdisk -l 2017-04-10-raspbian-jessie-lite.img

Disk 2017-04-10-raspbian-jessie-lite.img:1.2GiB,1297862656 bytes,2534888 sectors

units:sectors of 1 * 512 = 512 bytes

Sector size (logical/physical): 512 bytes / 512 bytes

I/O size (minimum/optimal): 512 bytes / 512 bytes

Disklabel type: dos

Disk identifier: 0x84fa8189


Device 					Boot Start  End 	Sectors    Size 	Id 	Type 

2017-04-10-raspbian-jessie-lite.img1	8192	   92159	83968	   41M		c	W95 FAT

2017-04-10-raspbian-jessie-lite.img2	92160	   2534887	2442728	   1.2G		83	Linux


挂载主分区：

>sudo mount -o loop,offset=47185920 2017-04-10-raspbian-jessie-lite.img /mnt

(92160 * 512 = 47185920)

挂载引导分区：

sudo mount -o loop,offset=4194304,sizelimit=47185408 2017-04-10-raspbian-jessie-lite.img /mnt/boot

(8192 * 512 = 4194304 ; 92159 * 512 = 47185408)


5、打包

>>cp arch/arm64/boot/Image /mnt/boot/kernel8.img

> cp arch/arm64/boot/dts/broadcom/bcm2710-rpi-3-b.dtb /mnt/boot/

>编辑/mnt/boot/config.txt ，添加：

kernel=kernel8.img


安装内核模块：

>sudo make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- INSTALL_MOD_PATH=/mnt modules_install

>sudo umount /mnt/boot

>sudo umount /mnt


现在，我们可以把64位内核刷新到我们的raspberry pi 3！