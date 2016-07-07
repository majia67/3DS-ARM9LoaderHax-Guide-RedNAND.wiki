[**任何** sysUpdater的变种，*不单单* 是PlaiSysUpdater，都有*非常* 小的概率在降级完成并重启时造成"软变砖"。这会造成系统直接启动到 Nintendo error screen并引导用户关闭机器。](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[目前造成这种情况的原因还未知，但可以通过在降级*之前*格式化系统来避免。这个问题似乎在 大使机（ambassador status） 或者 装了DSiWare的系统上 特别容易发生。](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[如果该错误发生，*只能* 使用安全模式（A + R + L + 十字上键）升级到最新版本的系统来修复。](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

[目前最新版本的系统（11.0.0）已经完全屏蔽了软降级。如果遇到这个错误并升级到了最新的系统版本，就只能使用硬降级来降低系统版本。](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

---

*如果你遇到了这个错误并且无法使用恢复模式，只要你的3DS完全丢失了与任何接入点的连接（如接入点超出了范围），你就可以修改连接设置。*

目前版本的PlaiSysUpdater（适用于9.2.0以上版本的系统）使用了一个不稳定的漏洞，所以可能光正确加载按键提示就要试很多次。

如果PlaiSysUpdater在降级过程中奔溃了（这时不时会发生），你可以通过长按电源键关机。你的系统将会是“部分降级的”，这可以恢复。

尽管一个部分降级的系统可能会在系统版本里面显示9.2.0，但这是不够的。你必须从头开始再次降级，以便安装之前没有成功安装的文件。只要你使用推荐版本的PlaiSysUpdater，browserhax就会一直可用。

**你必须使用对应于你设备/区域的降级包，否则会变砖。**

**如果你的系统版本是11.0.0，你必须使用硬降级来成功完成这个部分。**

#### 步骤概览

3DS有两个内置的处理器，arm9和arm11。arm11处理器负责运行所有的游戏和用户难以处理的应用，而arm9处理器负责主要的安全特性，像管理秘钥和验证签名。

通过进入HBL，我们已经成功突破了[3DS安全系统](https://smealum.github.io/3ds/32c3/#/19)的外围，即arm11用户界面。这意味着我们现在拥有其它任何常规游戏或者应用程序的权限。我们想更进一步。

最后一个无需额外安装步骤和硬件设备才能利用的arm9内核漏洞已在9.3.0版本中被修复，这意味着为了使我们获得最高权限以启用arm9loaderhax，我们必须降级到一个9.3.0以下的版本。

在这种情况下，我们利用一个arm11内核漏洞，昵称叫["svchax"](https://github.com/aliaspider/svchax)，以获取安装和卸载系统组件的权限。这会使我们能够卸载目前的系统组件并用旧版本的系统组件代替，以重新解开之前被修复的漏洞，如9.2.0及以下版本的arm9内核漏洞。

有关3DS安全系统的更多介绍，参见[yifanlu](https://github.com/yifanlu/)的[博客](http://yifan.lu/2016/04/06/the-3ds-cryptosystem/)。

#### 你需要

* HBL和一个已经安装的进入点（如menuhax）
* 最新版本的[PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* 最新版本的[EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* 针对你的设备和区域的9.2.0系统固件包:
 +    [新3DS 9.2.0 - 欧版](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY
) ([镜像](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [新3DS 9.2.0 - 日版](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [新3DS 9.2.0 - 美版](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))        
~    
 +    [老3DS 或 2DS 9.2.0 - 欧版](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [老 3DS 或 2DS 9.2.0 - 日版](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [老 3DS 或 2DS 9.2.0 - 美版](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### 具体步骤

**如果你的系统版本已经是9.2.0-20，跳到第22步开始。**

1. **现在可以使用[存档管理器](https://github.com/meladroit/svdt/releases)来备份你认为重要的存档（以防万一）**
2. 从PlaiSysUpdater压缩包中拷贝并覆盖`3ds`文件夹到你的SD卡根目录
3. 从EmuNAND9压缩包中拷贝并覆盖`3ds`文件夹到你的SD卡根目录
4. 如果你的SD根目录有`updates`文件夹，删除它
5. 从9.2.0固件压缩包中拷贝`updates`文件夹到你的SD卡根目录
6. 弹出你的SD卡，并把它插回你的3DS
7. 启动到HBL（如果你按照本教程前面的部分进行了，你可以在启动时按下十字下键来进入HBL）
**如果你使用supermysterychunkhax（精灵宝可梦超级不可思议的迷宫）或smashbroshax（任天堂明星大乱斗）作为你的HBL进入方式，你需要先打开任意一个自制程序（如menuhax_manager），然后退回HBL（这会修复内存信息）。否则svchax将不能正确初始化。**
8. 打开PlaiSysUpdater
9. 如果你没有看到按键提示，长按电源键关机，然后再试一次（可能要试很多次）
10. 如果你看见了按键提示，继续操作
11. 按Y键降级到9.2.0
12. 如果你卡在"HAX INIT"，长按电源键关机，然后再试一次（可能要试很多次）
12. 等待，即使看起来卡住了（屏幕显示完全不变）也不要触碰任何东西
13. 如果卡住差不多有30秒，可以关机再试一次。
14. 如果在安装开始前出现错误信息，长按电源键关机，然后再试一次（可能要试很多次）
15. 如果你在安装中途出现错误，参见本部分一开始对“部分降级”的说明。
16. 如果你卡在"Rebooting in 10 seconds"这一行超过10秒钟，可以通过长按电源键关机
17. 如果在降级后出现黑屏，参见[问题排查](https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/Troubleshooting#ts_sys_down)
18. 启动系统成功后，修改一下主题，再改回来，使原来的menuhax失效
19. 重新利用browserhax安装menuhax（只要按menuhax_manager里面的install即可，无需再次配置）
20. 检查系统设置，你现在的版本应该是9.2.0
21. 从你的进入点（如menuhax）进入HBL
22. 打开EmuNAND9 **（可能需要多试几次）**
23. 选择EmuNAND Manager Options，然后将SysNAND备份到`sysNAND.bin`
24. 在主菜单按下Select键以弹出你的SD卡
25. 把你的SD卡插入电脑，将`sysNAND.bin`和`sysNAND.bin.sha`文件拷贝到一个安全的位置，并在不同的地方多做几个备份。这个文件是你今后机器变砖时的救命稻草**（你的备份文件的大小必须和[这个](https://github.com/Plailect/Guide/wiki/NAND-Size)页面里显示的相吻合，否则你得删掉它，重新再做一份！）**
26. 拷贝完之后你可以将`sysNAND.bin`和`sysNAND.bin.sha`文件从你的SD卡中删除
26. 将SD卡插回你的3DS，然后按下Start键重启