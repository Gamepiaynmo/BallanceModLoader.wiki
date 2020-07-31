
# Ballance Mod Loader

[English Version](https://github.com/Gamepiaynmo/BallanceModLoader/wiki/Home)

如果你玩过Minecraft并且听说过Forge的话，那你应该很容易理解Ballance与BML的关系。

Ballance Mod Loader (BML)是一个免费、开源的模组制作接口，用于拓展Ballance游戏的固有内容。

### 安装

前往发布页面并下载最新的程序包（不要下载dev包除非你想自己开发mod）。将所有内容解压到Ballance的根目录。压缩包内容如下：

* BuildingBlocks文件夹下的BML.dll；
* ModLoader文件夹。

在打开游戏之前，请确保Player.exe的兼容性在Windows XP或以上（Windows 7，Windows 8等）。如果安装无误，那么你将在游戏窗口的上方看到BML的信息。

![](figures/HelloWorld.png)

### 安装模组 / 地图

所有模组文件都存放在Ballance根目录下的ModLoader/Mods文件夹中。要卸载一个mod，只需要在ModLoader/Mods移除相关文件。

BML提供了一个全新的安装自制地图的方式。之前安装自制地图需要自行重命名并替换原有的关卡文件，安装BML之后只需要将所有自制地图文件放在ModLoader/Maps目录下。在游戏中的关卡选择界面，你可以看到一个三角形的按钮，点击即可进入自制地图选择界面。可以使用上方的搜索框来查找地图（可以使用拼音）。

![](D:/GPIAY/Ballance/BallanceModLoader.wiki/figures/CustomMap.png)

### 卸载

前往Ballance的根目录，并删除BuildingBlocks文件夹下的BML.dll文件。如果想要清除所有BML相关的数据（安装的mod，地图，配置文件等），请将ModLoader文件夹也一并删除。

### 错误反馈

如果安装BML后游戏崩溃，或者遇到了bug，请在GitHub发起新的Issue，并提供以下信息：

* 详细描述你遇到的情况；
* 可能的话请附上相关截图；
* 附上ModLoader.log文件的内容（在ModLoader文件夹下）。