+ <a name="faq_latestfw" />**问：** *我的系统是最新版本，可以破解吗？*    
  **答：** 参见[这里](https://www.reddit.com/r/3dshacks/comments/4iry4s/)。

+ <a name="faq_n3ds" />**问：** *对于新3DS、老3DS和2DS是否需要做不同的处理？*    
  **答：** 所有型号均按照同一种方式进行破解；OTPHelper会自动检测你使用的是哪个型号的机器，并在你选择“One Click Setup”（一键安装）时执行相应的操作，包括将你新3DS上变砖的RedNAND修复。

+ <a name="faq_updatecfw" />**问：** *我如何升级Luma3DS？*    
  **答：** 使用Luma3DS Updater（Luma3DS升级器）。

+ <a name="faq_rednand" />**问：** *RedNAND和EmuNAND有什么区别？*    
  **答：** RedNAND和EmuNAND是[NAND redirection（NAND重定向）](http://3dbrew.org/wiki/NAND_Redirection)的不同实现版本，在具体的处理细节上有一些小的区别。 相比EmuNAND，RedNAND的好处在于，它会*始终*使用设备所能提供的最小的[NAND size（NAND大小）](https://github.com/Plailect/Guide/wiki/NAND-Size)，而不管SysNAND芯片的大小。例如，一个主机内部NAND芯片大小为1.8GB的新3DS用户在进行RedNAND备份的时候，备份大小是1.2GB。

+ <a name="faq_gatewaysky" />**问：** *我听说做破解需要使用一些有偿的工具(Gateway，Sky3DS，等等)，我是否真的需要用到？*    
  **A:** 不。arm9loaderhax是一种在启动的早期阶段加载漏洞的高级破解方式，这为制作完全自制的系统固件（即完美破解）提供了可能。

+ <a name="faq_gatewaysaves" />**问：** *我如何将Gateway中的游戏存档迁移到机器内安装的游戏中？*    
  **答：** 参见[这里](https://gbatemp.net/threads/425743/)。

+ <a name="faq_need" />**问：** *完成本教程需要哪些东西？*    
  **答：** 本教程完全可以使用自有软件完成，或者**如果你的系统版本在10.6.0或10.7.0**，还需要一个对应的游戏卡带。 
    *注意：如果你使用一个游戏做破解，你需要使用它进入HomeBrew Launcher，而不是browserhax或menuhax。当你完成降级到9.2.0之后，你就不再需要使用游戏卡带来完成本教程的剩余部分。*

+ <a name="faq_risky" />**问：** *破解我的机器风险有多大？*    
  **答：** 除非你忽略/跳过所有的安全检查，否则现在*基本上*不可能变砖。

+ <a name="faq_piracy" />**问：** *我可以用这个破解玩盗版游戏吗？*    
  **答：** [是的（点开有彩蛋）](https://github.com/Cruel/freeShop/releases)。不要再问我任何有关盗版游戏的相关问题，有很多资料对此有详细阐述。

+ <a name="faq_piracy_online" />**问：** *我能否在玩盗版游戏的时候联网而不被ban机（机器被任天堂锁定）*    
  **答：** 如果你是通过CIA来安装游戏，你不会被ban机。如果使用烧录卡，有可能会。

+ <a name="faq_piracy_header" />**问：** *我是否需要使用一个叫做private header（私有头部信息）的东西？*    
  **答：** 仅当你使用烧录卡的时候需要，用CIA安装游戏不需要。

+ <a name="faq_homebrew" />**问：** *我可以通过这个破解来运行很棒的自制程序和模拟器吗？*    
  **答：** 可以！自制固件不仅能运行Homebrew Launcher（HBL），还能让你在任何操作系统版本上都保持破解状态，这就意味着即使你升级系统，破解还存在。

+ <a name="faq_regionfree" />**问：** *我可以通过这个破解来玩别的区域的游戏么？*    
  **答：** Luma3DS支持跨区补丁，使得用户可以安装和运行任何区域的游戏，无需额外操作。

+ <a name="faq_updates" />**问：** *升级CFW SysNAND（自制的系统固件）是否安全？*    
  **答：** 是的，但是如果你很担心出问题，可以等到确认安全的消息出来之后再升级。

+ <a name="faq_support" />**问：** *我应该在哪里获取支持？*    
  **答：** 请直接联系我或者其它的Channel Operator[#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4)。如果您想联系本教程的翻译人员获取帮助，请直接在Issues中提问，我们会尽快回答您的问题。

+ <a name="faq_le4gbsd" />**问：** *我可以使用4GB或更小的SD卡来完成本教程吗？*    
  **答：** 4GB或许可以，但是如果更小就有点太勉强了，因为EmuNAND本身就会占用掉1GB的存储空间，而NAND备份也很大。你可能需要更经常地将SD卡上的数据导入到电脑中。风险自负。

+ <a name="faq_ge128gbsd" />**问：** *我能使用128GB或更大的SD卡吗？*    
  **答：** 可以，但是有些用户反映使用如此大容量的SD卡会造成速度变慢。请不要将你的卡格式化为exFAT格式。你应该把卡格式化为FAT32格式。

+ <a name="faq_movesd" />**问：** *完成本教程后，如果我想更换SD卡该怎么做？*    
  **答：** 把所有原SD卡上的文件拷贝到新SD卡上就行了。

+ <a name="faq_NNID" />**问：** *我可以保留我的NNID吗？*    
  **答：** 如果你在教程开始之前已经登录了NNID，并且严格按照教程的步骤进行，完成教程后你的NNID还在。

+ <a name="faq_systransfer" />**问：** *系统迁移该怎么做？*    
  **答：** 当你完成本教程之后，你可以从或者迁移到一台做过arm9loaderhax破解的3DS或2DS上，就像你在未破解设备或者EmuNAND上进行的那样（在迁移过程中你会丢失所有的非法游戏/主题/DLC，包括非法游戏在内的存档会保留）。

+ <a name="faq_nopc" />**问：** *没有电脑也能完成本教程吗（例如用一台安卓手机）？*    
  **答：** 没有电脑应该至多能完成到第三部分（能运行EmuNAND）。但本教程的第四部分目前需要用一台电脑来将FBI植入Health & Safety应用中。

+ <a name="faq_problem" />**问：** *求助！出了一些意外，我的机器现在启动不了……*    
  **答：** 参见[[问题排查|Troubleshooting]]。
