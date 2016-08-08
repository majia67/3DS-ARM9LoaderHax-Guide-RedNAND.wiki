如果你启动不了你的3DS，请参阅本页面中的相关章节，并按照教程执行。问题解决后，便可回到主教程继续进行。

（本页面内容较多，请尝试使用Ctrl+F查找与你相关的内容）

**如果尝试了本页面的指导后问题仍未解决，请将SD卡上生成的所有.log文件复制到[Gist](https://gist.github.com/)，然后向我们求助，并附上你对问题的详细描述以及你尝试过的解决方案。**

## <a name="ts_browser" />基于浏览器的漏洞利用失效
基于浏览器的漏洞利用（例如browserhax和2xrsa）通常不够稳定并经常崩溃，但有时也可以尝试按照下面的步骤修复：

1. 打开浏览器，进入浏览器设置页面
   1. 移动到页面最底端，选择Initialize Savedata（初始化缓存）（有时也会叫做Clear All Save Data，清除所有缓存） 
   2. 再次尝试漏洞利用

## <a name="ts_safe_a9lh" />系统启动进入了SafeA9LHInstaller
你将错误的`arm9loaderhax.bin`文件拷贝到SD卡中了（你应该仅将SafeA9LHInstaller压缩包中的`3ds`文件夹和`SafeA9LHInstaller.dat`文件拷贝到SD卡中）

1. 使用正确的`arm9loaderhax.bin`
   1. 将Luma3DS压缩包中的`arm9loaderhax.bin`文件拷贝到你的SD卡根目录
   2. 按Select键重启机器，并继续按照教程进行

## <a name="ts_safe_a9lh_screen" />SafeA9LHInstaller中屏幕闪烁
这种情况偶尔会发生，但原因未知。按键仍能正常工作，但屏幕会一直闪烁。 

1. 按照教程正常执行
   1. 按下Select键安装arm9loaderhax
   2. 机器会重启

## <a name="ts_bs_rednand" />启动RedNAND时黑屏

1. 尝试重置Luma3DS的设置
   1. 删除SD卡上的`/luma/config.bin`文件
   2. 启动Luma3DS后重新设置
2. 尝试恢复RedNAND备份。*（你应该有一个备份）*

## <a name="ts_otphelper_verify_fail" />OTPHelper验证NAND失败

请根据错误信息执行相应步骤。

####"FIRM0 hash mismatch!"（FIRM0哈希值不匹配）

1. **停！不要进行任何操作。如果SYSNAND中安装了错误的固件，现在重启机器将直接造成变砖。**
3. 下载2.1.0版本的[firm.bin](https://mega.nz/#!R0NHBBhZ!R8EjGr9aL5iL_OFoGmDpXxtoIk4bLlFxE68ioo4zLEQ) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDVm55N1dhNmsyZjQ/view?usp=sharing))
2. 在3DS上，不断按B键，直到你看到主菜单
3. **小心地**按下**SELECT**键，弹出你的SD卡
4. **不要关闭你的3DS，**将SD卡拿出并插入你的电脑
5. 将`firm.bin`文件拷贝到你的SD卡根目录
6. 将SD卡重新插回3DS
7. 不断按**B**键，直到你看到主菜单
8. 选择"FIRM Dump & Inject..."（固件导出&注入）
9. 选择"EmuNAND FIRM0 Inject"，并选择`firm.bin`文件
11. 选择"EmuNAND FIRM1 Inject"，并选择`firm.bin`文件
12. 不断按B键，直到你看到主菜单
13. 选择"One Click Setup"（一键安装）
14. 如果仍然失败，从`sysNAND_original.bin`文件恢复SysNAND，从`emuNAND_formatted.bin`文件恢复RedNAND，并从第四部分 - 第IV节 - 步骤9开始尝试。

####"Validation Stage 1: FAILED"（验证阶段1：失败）和"Validation Stage 2: FAILED"（验证阶段2：失败）  

从`sysNAND_original.bin`文件恢复SysNAND，从`emuNAND_formatted.bin`文件恢复RedNAND，并从第四部分 - 第IV节 - 步骤9开始尝试。

####"Validation Stage 1: SUCCESS"（验证阶段1：成功）和"Validation Stage 2: FAILED"（验证阶段2：失败）  

这种情况通常都是由于固件碎片化（如rxTools糟糕的FBI注入，或某些Gateway的软件）导致OTPHelper不能检查固件的文件，但"验证阶段1：成功" 和 "验证阶段2：失败"绝大多数情况下都是误报。

你可以选择继续写入SysNAND，并自行承担风险；或者尝试将你的固件去碎片化：使用Decrypt9导出你的CTRNAND分区，然后使用类似[OSFMount](http://www.osforensics.com/tools/mount-disk-images.html)的工具在你的电脑上装载，然后使用类似[Defraggler](https://www.piriform.com/defraggler/download/standard)的工具将你装载的CTRNAND分区去碎片化。

## <a name="ts_otp_helper" />OTPHelper/Decrypt9不能回复/找不到我的NAND备份

1. 确保你的SD卡**根目录**没有名叫"Decrypt9"的文件夹
1. 尝试重新下载和拷贝OTPHelper的相关文件
3. 尝试使用类似`fsck.vfat <sd partition path>` (*nix系统)或`CHKDSK <sd drive letter> /F` (Windows系统)的命令检查你的SD卡是否有错误
2. 尝试备份你的SD卡文件，格式化SD卡并把文件拷贝回去
5. 换一张SD卡

## <a name="ts_sys_down" />降级后启动到SysNAND黑屏

1. 尝试将SD卡拿出后启动系统，启动完成后将SD卡插回。
   1. 长按电源键关闭你的3DS。
   2. 拔出你的SD卡。
   3. 启动3DS。
   4. 桌面菜单出现后，插回SD卡。
2. 如果你可以hardmod（硬改），并且有NAND备份，尝试将NAND备份写入SysNAND。
3. 尝试启动到恢复模式并升级你的系统 
   *老3DS降级到2.1.0的系统后，该方法很可能会失效。*    
   **新3DS降级到2.1.0后，尝试该方法会变砖。**
   1. 长按电源键关闭你的3DS。
   2. 按住L+R+A+Up键的同时，按下电源键开机。
   4. 如果进入安全模式，*仅当你有最新固件版本进入HBL的方法，并且能进行降级的情况下*，才升级你的3DS，并再次尝试降级。
4. 你的3DS可能变砖了。如要获取帮助，请在[#3dshacks on Rizon IRC](https://gate.omicron.pw/)提问。

## <a name="ts_sys_a9lh" />安装完arm9loaderhax后启动到SysNAND黑屏

1. 确保你有一个正常工作的payload
   1. 检查你的SD卡根目录有`arm9loaderhax.bin`文件。
2. 尝试重置Luma3DS的设置
   1. 删除SD卡上的`/luma/config.bin`文件
   2. 启动Luma3DS后重新设置
2. 尝试启动Hourglass9
   2. 在启动到Luma3DS时按住Start键
2. 尝试[这个测试版payload](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([镜像](https://drive.google.com/file/d/0BzPfvjeuhqoDanVaR3FTUTFqNFU/view?usp=sharing))。
   1. 将SD卡根目录的`arm9loaderhax.bin`文件重命名（如果有该文件的话）。
   2. 将新下载的`arm9loaderhax.bin`拷贝到你的SD卡根目录。
   3. 将SD卡插回3DS，按下电源键开机。
   4. 按A键。你的3DS应该会关机。这表示arm9loaderhax能正常工作，其它文件有损坏。你的机器**没有**变砖。
3. 你的3DS可能变砖了。如要获取帮助，请在[#3dshacks on Rizon IRC](https://gate.omicron.pw/)提问。

## <a name="ts_sys_blue" />启动时蓝屏（bootrom错误）

1. 你的3DS已变砖。
2. 你需要[硬改](https://gbatemp.net/threads/414498/)或维修/更换你的机器。