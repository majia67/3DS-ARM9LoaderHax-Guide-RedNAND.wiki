**如果你发现你因为某些原因卡在了2.1.0系统，请务必在尝试任何操作前先阅读[此页面](https://github.com/majia67/3DS-ARM9LoaderHax-Guide/3DS-Stuck-(2.1.0-Without-Functional-Browser))。这可以防止你的设备变砖！**

OTP是设备中一块特殊的区域，从中可以计算出每个设备独一无二的秘钥，尽管我们还不知道是怎么计算出的。

要想使用arm9loaderhax，就必须要用到OTP。它带给你的好处很多，至少你可以获得100%的启动速度，使你启动RedNAND像你往常启动sysNAND那样快（通过使用类似于Luma3DS这样的引导程序），并且使你在启动的很早阶段就获得Arm9的访问权限。将来这将可以使你能运行像Decrypt9这样的软件来回复变砖的设备，而不是通过拆机硬刷或者其它可怕的工具。

从系统版本3.0开始，OTP就在sysNAND启动的很早阶段被锁定了。有一个新3DS专属的破解，能在9.6版本的系统上使用，但是需要用到额外的硬件设施。我们的解决办法是通过降级RedNAND（以确保我们没有部分降级）到2.1系统，然后将RedNAND刷入sysNAND以获取OTP。

如果你已经有一个做好了的EmuNAND，你可以直接按照本节的步骤执行，把所有提到RedNAND的部分都看成是EmuNAND，而不用切换到RedNAND。

想了解更多信息，请参见[这里](https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/OTP-Info)和[这里](https://3dbrew.org/wiki/OTP_Registers).

**你的RedNAND的SecureInfo_A必须和你的SysNAND的SecureInfo_A一致，否则你的设备将变砖。如果你曾经改过你的RedNAND的区域，或者以任何方式修改过SecureInfo_A，你必须重做一个RedNAND，否则你的设备将变砖。**

**你必须用和你的设备区域相符的降级包来降级，否则你的设备将变砖。**

*如果你在使用ReiNAND，你必须使用最新版（v4.1及以上），否则你将无法降级EmuNAND/RedNAND上的NATIVE_FIRM，并且PlaiSysUpdater将100%降级失败。*

**如果你使用Luma3DS，但是没有按照第3部分做过，你需要将第三部分中适合你设备的`firmware.bin`文件拷贝到SD卡上`/luma/`文件夹下，否则降级会失败。**

#### 步骤概览

在本节中，我们将降级到2.1.0系统版本，以便利用2.1.0中的一个漏洞来提取你设备独一无二的[OTP](https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/OTP-Info)。这个OTP文件将被用来安装arm9loaderhax，并且**不能**和其它设备共享。

为了实现这一点，我们需要先备份RedNAND和SysNAND，并使它们为降级做好准备。方法是将各种需要用到的应用程序放置到你的SD卡上（包括注入FBI，一个CIA格式文件的安装器），然后格式化RedNAND。

我们使用RedNAND，而不是SysNAND，来进行实际的降级操作。这是因为如果降级失败或者出了什么差错，你只是损坏了你的RedNAND（可以通过SysNAND轻松恢复），而不是损坏了你的SYSNAND从而导致设备变砖（也就是没什么用的设备）。

在降级RedNAND之前，我们先格式化它两次（在创建了备份之后）。格式化可以避免与已经安装的用户软件造成任何冲突，进一步提升整个过程的安全性。

我们格式化两次而不是一次的原因，是因为决定RedNAND和SysNAND是否相链接的因素是它们是否被格式化了相同的次数。

对于大多数用户的情况来说，因为你在第三部分格式化了你的SysNAND，格式化RedNAND一次将会使这两个NAND的格式化计数都为1，并将它们重新链接起来，读取SD卡上的同一个目录。在我们的测试中，相链接的NAND在降级2.1.0的过程中会出现诡异的问题，因此我们需要将RedNAND再格式化一次，使他们重新解开链接。

做完这些准备工作之后，我们将RedNAND降级到老3DS的2.1.0固件。然后我们使用[d0k3](https://github.com/d0k3/)制作的一个非常好用的工具叫OTPHelper来进行接下来的工作，运行它的One Click Setup（一键安装）功能。

OTPHelper会首先检查你的设备是不是新3DS。如果是，它会应用一些防止变砖的操作（置换一个NAND头文件，并修复加密类型）以便让新3DS也能运行老3DS的固件（因为新3DS出厂的时候就是8.1.0版本以上的固件了）。

做完这步检查之后，OTPHelper会（在所有类型的设备上）验证RedNAND中应用程序的哈希值，确保在将RedNAND拷贝到SysNAND之前已成功到降级2.1.0。完成拷贝后，它会做一些最终检查以确保一切进展顺利，并重启系统。

启动到2.1.0系统后，我们使用一个基于浏览器的arm9内核漏洞（["2xrsa"](https://github.com/b1l1s/2xrsa) by [Bilis](https://github.com/b1l1s)）来启动OTPHelper，并导出你设备独一无二的OTP文件。之后恢复你的SysNAND备份，回到9.2.0系统。

#### 你需要

* 一个能正常工作的RedNAND和自制系统（你应该在第三部分完成后得到这些）
* 最新版的[Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* 最新版的[PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* 最新版的[TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* 最新版的[OTPHelper](https://github.com/d0k3/OTPHelper/releases/)
* 最新版的[FBI](https://github.com/Steveice10/FBI/releases/)
* 最新版的[Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* 适合你的设备和区域的2.1.0固件压缩包：
 +    [新3DS / 老3DS或2DS 2.1.0 - 欧版](https://mega.nz/#!MhcxXJKA!xcx62RvFiu7oKzCveqxUlDX1icv9UI-7BB1MoiWfn-Q) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDajdOM1QyQlhjRUk/view?usp=sharing))    
 +    [新3DS / 老3DS或2DS 2.1.0 - 日版](https://mega.nz/#!Ix9Fnb6Q!33ujhZnFLL48aY6mE_jEXuMFtCB7cugdg1eRH1geK94) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDYzBIckVEcW5IcW8/view?usp=sharing))   
 +    [新3DS / 老3DS或2DS 2.1.0 - 美版](https://mega.nz/#!EpExwB6K!jfMSznN3_aT14N7LyM_BDBonBQz0mQTs0fx5pURoneU) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDWWtBODVzQWxpZ3c/view?usp=sharing))    

#### 详细步骤

##### 第一节 - 准备工作

1. **现在最好使用一个[存档管理器](https://github.com/meladroit/svdt/releases)来备份所有你认为很重要的备份（做完第10 - 18步然后安装[HBL启动器](https://github.com/yellows8/hblauncher_loader/releases) CIA)（为了防止意外发生）**
1. 将OTPHelper压缩包中的`OTPHelper`文件夹和Decrypt9压缩包中的`Decrypt9WIP`文件夹拷贝到你SD卡的`/3ds/`目录下
2. 将PlaiSysUpdater压缩包中的`PlaiSysUpdater.cia`、TinyFormat压缩包中的`TinyFormat.cia`和OTPHelper压缩包中的`arm11.bin`和`arm9.bin`拷贝到你的SD卡根目录
18. 将你的SD卡插回你的3DS，并使用任何自制系统启动到RedNAND（如果你是参照本教程第3部分做的，你可以从HBL中运行Luma3DS来启动）
11. **确保你是在RedNAND（如果你是参照本教程第3部分做的，确保你的系统版本号前面有“EMU”字样）**
10. 将你的**RedNAND**升级到最新版本的系统（**不要进入SD卡管理或者退出系统设置，这样会使你启动到SysNAND**）
12. 重启并进入SysNAND
3. **确保你的Wifi是打开的（没有在SysNAND的桌面菜单设置中被禁用），否则你只能通过拔电池来把Wifi开关重置为开**
2. 在SysNAND上通过你所选的进入点进入HBL
11. 打开Decrypt9**（有时会需要多试几次）**，然后进入"EmuNAND Options"（EmuNAND选项），选择"Health & Safety Dump"选项来导出Health & Safety（健康与安全）应用到`hs.app`文件**（你可以使用十字上、下/左、右键来改变文件名）**
12. 按下Select键弹出你的SD卡，然后插入到你的电脑上
13. 解压Universal Inject Generator，然后将SD卡上的`hs.app`和FBI压缩包中的`FBI.cia`拷贝到`input`文件夹下
14. 双击`go.bat`*（Linux / Mac用户从Terminal（终端）执行`go.sh`）*
15. 将`FBI_inject_with_banner.app`拷贝到你的SD卡根目录，然后将SD卡重新插回3DS
16. 在Decrypt9上按下B键，然后进入"EmuNAND Options"，选择"Health & Safety Inject"选项
17. 按下键一次，选择`FBI_inject_with_banner.app`，然后按下A键确认注入
18. 回到主菜单，然后按下Start键重启
19. 在SysNAND上通过你所选的进入点进入HBL
20. 打开OTPHelper（有时会需要多试几次）
21. 选择"NAND Backup & Restore"
19. 将EmuNAND备份到`emuNAND_original.bin`**（你可以使用十字上、下/左、右键来改变文件名）**
29. 将SysNAND备份到`sysNAND_original.bin`
7. 在主菜单按下Select键弹出SD卡
8. 将SD卡插入电脑，拷贝`sysNAND_original.bin`和`emuNAND_original.bin`到一个安全的地方，因为你之后会需要用到它们**（你的备份文件必须与[这个](https://github.com/Plailect/Guide/wiki/NAND-Size)页面上的某个文件大小相匹配，否则你应该删掉它们并重新做一个！）**
9. 将SD卡上的`emuNAND_original.bin`文件删掉
9. 如果你的SD卡比较小，需要额外的空间，将SD卡上的`sysNAND_original.bin`文件也删掉
18. 将你的SD卡插回3DS，同时按下Start和右键以重启，并使用任何自制系统启动到RedNAND（如果你是参照本教程第3部分做的，你可以从HBL中运行Luma3DS来启动）
19. 在RedNAND上运行Health and Safety应用（现在是FBI）
20. 移动光标到`TinyFormat.cia`，然后按A键安装
21. 按下home键退出FBI，然后点击运行主界面上的TinyFormat图标
7. 按下Y键格式化**RedNAND**
8. 重启进入RedNAND，完成初始化过程，但*不要*登陆你的Nintendo Network ID（任天堂网络ID，NNID）
9. **重复第29 - 33步，不能跳过（换句话说，你要用TinyFormat格式化你的RedNAND两次，否则你的设备有可能在降级的时候变砖）**
10. 移除对设备进行过的任何TWL修改，否则PlaiSysUpdater会出错（如果你不知道这是在干嘛，别担心，因为大多数用户都不会做这个修改）
19. 运行Health and Safety应用（现在是FBI）
20. 移动光标到`PlaiSysUpdater.cia`，然后按A键安装

##### Section II - Downgrading
26. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
27. Open OTPHelper, then go to "NAND Backup and Restore", then select the "EmuNAND Backup" option
28. Backup your RedNAND to `emuNAND_formatted.bin`
29. Press Select on the main menu to eject your SD card
23. Put your SD card in your computer, then copy over `emuNAND_formatted.bin` to a safe folder on your computer
24. Delete any existing `updates` folder from your SD card root that may be left over from a previous downgrade or update
25. Copy the `updates` folder from the 2.1.0 firmware zip to the root of your SD card
27. Reinsert your SD card into your 3DS, press Start and right at the same time to reboot, then boot your 3DS into RedNAND using any CFW
28. Open PlaiSysUpdater **on RedNAND**
29. Press X to downgrade RedNAND to 2.1.0    
  + **If you encounter an error in downgrading related to NFIRM, make sure you have read the information just above the "Overview of steps" and done all relevant instructions**
30. If you encounter an error at any point during the downgrade, restore your RedNAND backup from `emuNAND_formatted.bin` using OTPHelper through the Homebrew Menu on SysNAND. Afterwards, you can retry the downgrade on RedNAND, restoring from backup whenever it fails until it goes through successfully. *This downgrade process can take many many tries in some situations, just keep trying until it works*     
31. **RedNAND will be bricked by the downgrade on New 3DS (not on Old 3DS), but you will no longer be able to get into it on either since no current CFW can boot a 2.1.0 RedNAND (a black screen when you try to load RedNAND is normal)**
32. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
33. Open OTPHelper
33. Select "One Click Setup" and confirm (you do not need to do an extra backup if asked, but you should make sure that you have copied the backup you made earlier to your computer as you **will** need it later). This can take a while.         
**(If this fails or gives you an error do NOT continue or you may BRICK; you should [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_otphelper_verify_fail))**
35. Cross your fingers
36. Reboot
37. If you get a black screen, boot with the SD card remove then reinsert when you see the home menu. If this fails, [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)

##### Section III - Getting the OTP

*(On 2DS at 2.1.0, the screen being stretched is normal)*

**There have been multiple reports of bricks caused by leaving a 2.1.0 New 3DS in sleep mode for long periods of time. Because of this, you should avoid leaving the device in sleep mode and could complete the remainder of Part IV without delay (this strictly applied to devices left in sleep mode for long periods of time, not devices that are being used).**

1. Go to `http://dukesrg.github.io/2xrsa.html?arm11.bin` on your 3DS
2. OTPHelper will launch, then select the "Dump otp.bin (0x100)" option
3. Press Select on the main menu to eject your SD card
4. Put your SD card in your computer, then copy over `otp.bin` to a safe folder on your computer.		
10. Ensure that `otp.bin` is 256 bytes
11. Backup `otp.bin` to multiple locations (such as online file storage)

##### Section IV - Restoring the System
2. Copy your `sysNAND_original.bin` backup from Section I to the root of your SD card
2. Reinsert your SD card into your 3DS then press B to return to the main menu
3. Go to "NAND Backup & Restore"
4. Restore SysNAND from `sysNAND_original.bin`
5. Cross your fingers
6. Reboot!