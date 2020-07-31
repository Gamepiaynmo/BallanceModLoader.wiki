<style type="text/css">
img{
	text-align: center;
	margin: 0 auto;
	zoom: 50%;
}
</style>

# Ballance Mod Loader

[English Version](https://github.com/Gamepiaynmo/BallanceModLoader/wiki/Home)

如果你玩过Minecraft并且听说过Forge的话，那你应该很容易理解Ballance与BML的关系。

Ballance Mod Loader (BML)是一个免费、开源的模组制作接口，用于拓展Ballance游戏的固有内容。

### 安装

前往发布页面并下载最新的程序包（不要下载dev包除非你想自己开发mod）。将所有内容解压到Ballance的根目录。压缩包内容如下：

* BuildingBlocks文件夹下的BML.dll；
* ModLoader文件夹。

在打开游戏之前，请确保Player.exe的兼容性在Windows XP或以上（Windows 7，Windows 8等）。如果安装无误，那么你将在游戏窗口的上方看到BML的信息。

<img src="figures/HelloWorld.png" style="zoom: 50%; text-align: center;" />

### 卸载

前往Ballance的根目录，并删除BuildingBlocks文件夹下的BML.dll文件。如果想要清除所有BML相关的数据（安装的mod，地图，配置文件等），请将ModLoader文件夹也一并删除。

### 错误反馈

如果安装BML后游戏崩溃，或者遇到了bug，请在GitHub发起新的Issue，并提供以下信息：

* 详细描述你遇到的情况；
* 可能的话请附上相关截图；
* 附上ModLoader.log文件的内容（在ModLoader文件夹下）。