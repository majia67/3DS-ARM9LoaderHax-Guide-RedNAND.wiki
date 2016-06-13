**请不要使用其它设备的OTP，否则你的设备一定会变砖！**

本教程的最后一步是安装arm9loaderhax和Luma3DS，以便启动机器的数毫秒内就能进入CFW。这要用到[AuroraWright](https://github.com/AuroraWright/)编写的SafeA9LHInstaller。

这将安装[Delebile版](https://github.com/delebile/arm9loaderhax)arm9loaderhax.

**如果你已经有最新的SysNAND + Cakes，想切换到最新的SysNAND + Luma3DS，只需参照"准备工作"一节。**

本教程使用"最新的SysNAND"模式，即我们将RedNAND拷贝到SysNAND（保留游戏等内容），然后安装arm9loaderhax来获得永久的SysNAND破解，无需再使用RedNAND。

我们还会配置通过arm9loaderhax启动payloads（负载）的能力，使我们能通过恢复备份，将通常情况下变砖的设备解砖。

#### 步骤概览

本节我们将完成之前所有工作的最终目的：安装arm9loaderhax。

这几乎是所有设备破解中最好的一种，因为它能被永久安装到NAND固件分区中，并在大多数系统文件启动前运行，使得它不仅可以在*任何*版本上生效，而且能保护其自身，并可以从大多数使非a9lhax的3DS变砖的情况恢复，如一个损坏的home菜单或者安装了一个错误的title（条目，如系统文件、游戏、软件等等）。

当我们利用第四部分中获取到的设备专属OTP安装完payload之后，我们安装一个CFW来利用这个破解。在加载完NAND之后，arm9loaderhax会启动`arm9loaderhax.bin`文件，它可以是任何有效的arm9 payload。你可以随时替换该文件，尽管Luma3DS运行在启动时按下按键来启动对应的arm9 payloads。

本教程中，我们使用[AuroraWright](https://github.com/AuroraWright/)提供的Luma3DS来直接启动一个破解过的补丁，使我们能完全避免使用RedNAND，从而极大地简化使用破解的3DS系统的步骤，并节省SD卡的空间。

当arm9loaderhax安装好，并且Luma3DS正确配置之后，我们将SD卡上的数据备份，然后用EmuNAND9格式化它来移除RedNAND，恢复之前被它占用的空间。

在这个过程当中，我们还会安装像**FBI** *（安装CIA格式的游戏和应用）*，**Luma3DS Updater（升级助手）** *（轻松升级我们安装的CFW）*，**Uncart** *（将数字卡带的内容转换为CIA）*，**Hourglass9** *（使我们在启动进入系统前能恢复NAND备份）*和**EmuNAND9** *（管理RedNAND安装，及其它一些有用的功能）*。

#### 你需要

* [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
* [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
* [aeskeydb.bin](https://mega.nz/#!lhMnnDRJ!1ss7wJNU6ep02nCzEBHLytZd6he79UAnvq7G9hzL2uk) ([镜像](https://drive.google.com/open?id=0BzPfvjeuhqoDdGRPbzltTzJTRzg))
* 最新版的[hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* 最新版的[Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
* 最新版的[Hourglass9](https://github.com/d0k3/Hourglass9/releases)
* 最新版的[EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* 最新版的[SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* 最新版的[Uncart for arm9loaderhax](https://github.com/AuroraWright/uncart/releases)
* 最新版的[Luma3DS Updater](http://3ds.intherack.com/files/lumaupdate_1.2.0.cia)
* *新3DS:*
    + Luma3DS NTR 压缩包[firmware bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing))
* *老3DS:*
    + Luma3DS NTR 压缩包[firmware bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing))

#### 详细步骤

##### 第一节 - 准备工作

2. 如果你的SD卡根目录有`EmuNAND9`文件夹，将其删除
3. 解压缩`data_input.zip`，拷贝`a9lh`文件夹到你的SD卡根目录
3. 解压缩`payload_input.zip`，拷贝`a9lh`文件夹并覆盖到你的SD卡根目录
4. **将你设备专属的`OTP.bin`（你在第四部分获得）拷贝到你SD卡根目录下的`/a9lh/`文件夹中**
1. 将SafeA9LHInstaller压缩包中的`3ds`文件夹拷贝并覆盖到你的SD卡根目录
2. 将SafeA9LHInstaller压缩包中的`SafeA9LHInstaller.dat`文件拷贝到你的SD卡根目录
3. 将hblauncher_loader压缩包中的`hblauncher_loader.cia`文件拷贝到你的SD卡根目录
4. 将`lumaupdate_1.2.0.cia`拷贝到你的SD卡根目录
1. 将Luma3DS压缩包中的`arm9loaderhax.bin`和`luma`文件夹拷贝到你的SD卡根目录
7. 将Hourglass9压缩包中的`Hourglass9.bin`文件拷贝到你SD卡的`/luma/payloads/`目录下
5. 在`/luma/payloads`文件夹中，将`Hourglass9.bin`重命名为`start_Hg9.bin`
1. 将EmuNAND9压缩包中的`3ds`文件夹拷贝并覆盖到你的SD卡根目录
7. 将EmuNAND9压缩包中的`EmuNAND9.bin`文件拷贝到你SD卡的`/luma/payloads/`目录下
5. 在`/luma/payloads`文件夹中，将`EmuNAND9.bin`重命名为`y_EmuN9.bin`
7. 将Uncart压缩包中的`arm9loaderhax.bin`文件拷贝到你SD卡的`/luma/payloads/`
5. **在`/luma/payloads`文件夹中，将`arm9loaderhax.bin`重命名为`x_Uncart.bin`**
1. 将`aeskeydb.bin`文件拷贝到你的SD卡根目录
3. 将Luma3DS NTR Firmware压缩包中的`firmware.bin`文件拷贝到`/luma/`文件夹中
2. 将第四部分第一节中的`emuNAND_original.bin`备份拷贝到你的SD卡根目录

##### 第二节 - 安装arm9loaderhax

12. 将你的SD卡插回你的3DS
14. 在SysNAND上通过你所选的进入点进入HBL
13. 运行SafeA9LHInstaller
14. 选择Full Install
15. 安装程序将在你的设备上安装arm9loaderhax（速度很快）
16. 在启动时按下select键，进入Luma3DS的菜单
  + 如果黑屏，参见[问题排查](https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/Troubleshooting#ts_sys_a9lh).    
  + 如果你进入了SafeA9LHInstaller，参见[问题排查](https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/Troubleshooting#ts_safe_a9lh).

##### 第三节 - 配置Luma3DS

1. 通过方向键和A键来启用以下设置：    
 + "Autoboot SysNAND"（自动启动SysNAND）
 + "SysNAND is updated"（SysNAND已更新到最新版）
 + "Force A9LH detection"（强制A9LH检测）
 + "Show current NAND in System Settings"（在系统设置中显示当前NAND）
 + "Show GBA boot screen in patched AGB_FIRM"（在打过补丁的AGB_FIRM中显示GBA的启动画面）
2. 如果你正在使用新3DS，你*还*应该启用如下设置：
 + 移动"New 3DS CPU"设置栏的光标到"Clock+L2(x)"，以提升游戏性能
2. 按下Start键保存设置并重启

##### 第四节 - 将RedNAND数据拷贝到SysNAND

11. 重启，在启动时按下Start键，以便通过arm9loaderhax启动Hourglass9
1. 进入"SysNAND Backup/Restore..."
2. 选择"SysNAND Restore"
3. 确认，以便从`emuNAND_original.bin`文件中还原备份

##### 第五节 - 将你SD卡上的RedNAND删除

2. 回到主菜单，按下Select键，弹出SD卡
4. 将你SD卡根目录下的`emuNAND_original.bin`文件删除
3. **将你SD下的所有文件备份到你电脑上的一个空文件夹中，因为下一步SD卡上所有文件都会被删除**    
（如果你做过本教程的第三部分，你可以删除那时做的SD卡备份，用现在的这份代替）
0. 将你的SD卡插回你的3DS
2. 在启动时按下Y键以便运行EmuNAND9
4. 进入"SD Format Options"，选择"Format SD..."
5. 选择"Format SD (No EmuNAND)"
9. 忽略有关`starter.bin`的提示并继续
6. 回到主菜单，按下Select键，弹出SD卡
9. 将你的SD卡插入电脑，并把所有文件复制回去

##### 第五节 - 收尾工作

14. 将你的SD卡插回你的3DS
15. 在EmuNAND Manager Options中，给SysNAND做一个备份，起名`sysNAND.bin`
14. 回到主菜单，按下Select键，弹出SD卡，并插入你的电脑
17. 将`sysNAND.bin`改名为`sysNAND-A9LHAX.bin`，并将它拷贝到你电脑中一个安全的位置；这是一个带有arm9loaderhax的系统备份**（你的备份文件必须与[这个](https://github.com/Plailect/Guide/wiki/NAND-Size)页面上的某个文件大小相匹配，否则你应该删掉它们并重新做一个！）**
15. 将SD卡上的`sysNAND-A9LHAX.bin`文件删除
7. 将你的SD卡插回你的3DS，按下Start键重启
6. 通过系统设置，将你的自制SysNAND系统升级到最新版本（如果还没有的话）
8. 打开Health and Safety（现在是FBI）
9. 选择"SD"
9. 选择`hblauncher_loader.cia`文件，按A键安装
9. 选择`lumaupdate_1.2.0.cia`文件，按A键安装
10. 按下home键退出
10. 在主界面点击HBL的图标，运行一次HBL，确保payload能正常工作
14. 重启！

如果一切都按照计划进行，arm9loaderhax will be installed to your device, your RedNAND will have been copied to your SysNAND, you will no longer need RedNAND, you will have a CIA installer, and you'll be able to launch the Homebrew Launcher from an icon on your home menu. Your device will now automatically launch into CFW SysNAND.

You can now use Luma3DS Updater to update your Luma3DS to the latest version just by opening it and pressing A. *(This is not the same thing as a System Update; it just downloads and extracts the newest Luma3DS files)*

You will no longer be able to boot without the SD card in, that is normal.    
You will now boot a Custom Firmware based SysNAND by default.    
You can now hold Select on boot to launch the Luma3DS configuration menu.    
You can now hold Start on boot to launch Hourglass9, a full featured NAND tool.    
You can now hold Y on boot to launch EmuNAND9, a full featured RedNAND and SD management tool.    
You can now hold X on boot to launch Uncart, a tool for [converting a physical game cart](https://www.reddit.com/r/3dshacks/comments/4hwuhf/) to an installable file.    
You can remove any extra files from the root of the SD card that are not in the image.    

![SD Card](http://i.imgur.com/TbXejSM.png)