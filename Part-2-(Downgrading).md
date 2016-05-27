### [先读这个（issue原文，下面是翻译）](https://github.com/Plailect/PlaiSysUpdater/issues/8#issuecomment-218588857)

**任何** sysUpdater的变种，*不单单* 是PlaiSysUpdater，都有*非常* 小的概率在降级完成并重启时造成"软变砖"。这会造成系统直接启动到 [Nintendo error screen](https://www.3dbrew.org/wiki/ErrDisp)并引导用户关闭机器。

目前造成这种情况的原因还未知，但可以通过在降级*之前*格式化系统来避免。这个问题似乎在具有ambassador状态或者装了DSiWare的系统上特别容易发生。

如果该错误发生，*只能* 使用安全模式（A + R + L + 十字上键）升级到最新版本的系统来修复。

目前最新版本的系统（11.0.0）已经完全屏蔽了软降级。如果遇到这个错误并升级到了最新的系统版本，就只能使用[硬降级](https://github.com/Plailect/Guide/wiki/Hardmod-Downgrade)来降低系统版本。

---

*如果你遇到了这个错误并且无法使用恢复模式，只要你的3DS完全丢失了与任何接入点的连接（如接入点超出了范围），你就可以修改连接设置。*

目前版本的PlaiSysUpdater（适用于9.2.0以上版本的系统）使用了一个不稳定的漏洞，所以可能光正确加载按键提示就要试很多次。

如果PlaiSysUpdater在降级过程中奔溃了（这时不时会发生），你可以通过长按电源键关机。你的系统将会是“部分降级的”，这可以恢复。

尽管一个部分降级的系统可能会在系统版本里面显示9.2.0，但这是不够的。你必须从头开始再次降级，以便安装之前没有成功安装的文件。只要你使用推荐版本的PlaiSysUpdater，browserhax就会一直可用。

**你必须使用对应于你设备/区域的降级包，否则会变砖。**

**如果你的系统版本是11.0.0，你必须使用硬降级来成功完成这个部分。**

#### 步骤一览

3DS有两个内置的处理器，arm9和arm11。arm11处理器负责运行所有的游戏和用户难以处理的应用，而arm9处理器负责主要的安全特性，像管理秘钥和验证签名。

通过进入HBL，我们已经成功突破了[3DS安全系统](https://smealum.github.io/3ds/32c3/#/19)的外围，即arm11用户界面。这意味着我们现在拥有其它任何常规游戏或者应用程序的权限。我们想更进一步。

最后一个无需额外安装步骤和硬件设备才能利用的arm9内核漏洞已在9.3.0版本中被修复，这意味着为了使我们获得最高权限以启用arm9loaderhax，我们必须降级到一个9.3.0以下的版本。

在这种情况下，我们利用一个arm11内核漏洞，昵称叫["svchax"](https://github.com/aliaspider/svchax)，以获取安装和卸载系统组件的权限。这会使我们能够卸载目前的系统组件并用旧版本的系统组件代替，以重新解开之前被修复的漏洞，如9.2.0及以下版本的arm9内核漏洞。

有关3DS安全系统的更多介绍，参见[yifanlu](https://github.com/yifanlu/)的[博客](http://yifan.lu/2016/04/06/the-3ds-cryptosystem/)。

#### What you need

* The Homebrew Launcher and an installed entrypoint (such as menuhax)
* The latest release of [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* The latest release of [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* The 9.2.0 firmware pack zip file for your device and region:
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY
) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JAP](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))        
~    
 +    [Old 3DS or 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### Instructions

**If you are already on 9.2.0-20, skip to step 18.**

1. **Right now is a good time to use a [save manager](https://github.com/meladroit/svdt/releases) to backup any saves you care about (just in case something goes wrong unexpectedly)**
1. Copy and merge the `3ds` folder from the PlaiSysUpdater zip to root of your SD card
2. Copy and merge the `3ds` folder from the EmuNAND9 zip to root of your SD card
2. Delete any existing `updates` folder from your SD card if there is one
3. Copy the `updates` folder from the 9.2.0 firmware zip to the root of your SD card
4. Eject your SD card and put it back in your 3DS
5. Boot into the Homebrew Launcher (if you followed the previous part, you can do this by holding D-Pad down on boot)    
**If you are using supermysterychunkhax or smashbroshax as your entrypoint, you should open any homebrew application (such as menuhax_manager) then close it back to the Homebrew Launcher (which will fix memory contents). If you do not, svchax will not init properly.**
6. Open PlaiSysUpdater
7. If you do not see the button prompts, power off your 3DS by holding the power button and try again (this can take many tries)
8. If you see button prompts, proceed
9. Press Y to downgrade to 9.2.0
10. Wait; do not touch anything even if it appears to freeze
10. If, after around 30 seconds, it is still frozen, it is safe to power off and try again
11. If you get an error before installation, power off your 3DS by holding the power button and try again (this can take many tries)
12. If you get an error in the middle of installation, follow the instructions in the beginning for partial downgrades
13. If you freeze on the "Rebooting in 10 seconds" line for longer than 10 seconds, it is safe to power off your 3DS by holding the power button
14. If you get a black screen after downgrading, [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)
14. When you have booted, change your theme to anything else, then change it back to remove the old menuhax version
14. Reinstall menuhax using browserhax and the HomeBrew Launcher (you do not need to reconfigure, just press install in menuhax_manager)
15. Check the system settings, you should be on 9.2.0
16. Launch the Homebrew Launcher using the entrypoint of your choice (such as menuhax)
17. Open EmuNAND9 **(This can sometimes take a few tries)**
18. Go to EmuNAND Manager Options, then backup SysNAND to `sysNAND.bin`
20. Press Select on the main menu to eject your SD card
21. Put your SD card in your computer, then copy `sysNAND.bin` to a safe location; make backups in multiple locations; this backup will save you from a brick if anything goes wrong in the future **(Your backup should match one of the sizes on [this](https://github.com/Plailect/Guide/wiki/NAND-Size) page; if it does not, you should delete it and make a new one!)**
22. You can delete `sysNAND.bin` from your SD card after copying it
23. Reinsert your SD card into your 3DS, then press Start to reboot