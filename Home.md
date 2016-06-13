### 最后更新：2016年6月13日
## 本教程尽量保证及时和英文原版同步更新，但是以英文教程为准！刷机有风险，风险需自负！

**目前已完成主教程翻译。其余辅助章节将陆续完成翻译。主教程的更新升级将放在更高优先级。**

**这段时间陆陆续续有其它玩家对翻译进行润色，感谢大家的齐心协力。但是请注意不要将我没有翻译的某些英文单词直接修改成中文，因为这往往是实际操作时用到的软件中的具体显示内容，修改后会对其它人刷机造成障碍。更好的办法是在后面加一个括号，放上中文翻译。谢谢配合！**

[AGE (a9lh guide enhancement，一个查看本教程的浏览器辅助工具)](http://bob.me.tz/age/)

[Click here to visit the original English version of this tutorial (written by Plailect).](https://github.com/Plailect/Guide/wiki)

[Pour visiter ce tutoriel en français, cliquez ici (traduit par Ginkyway).](https://github.com/Ginkyway/Guide/wiki/Accueil)    
[Para visitar este tutorial en Español, pulsa aquí (traducido por egarrote).](http://www.elotrolado.net/hilo_mega-tuto-instalar-arm9loaderhax-y-AuReiNand_2162112)    
[Para visitar este tutorial em português, clique aqui (traduzido por HenryLeon e asaver).](https://github.com/HenryLeonheart/Guide_Portuguese/wiki)    
[~~Para visitar este tutorial em Português Brasileiro, clique aqui (traduzido por Haagenti).~~](https://github.com/Haagenti/Guide-pt_BR/wiki)    
[Für den Deutschen Guide klickt hier (Übersetzt von Konsolenumbau.Expert).](https://github.com/KonsoleHL/Guide/wiki)    

**横线划掉的翻译版教程已经过时，如果按照其指引操作，将会使你的设备变砖！**

#### 请先阅读完整个教程，然后再开始操作。

**在开始之前，你要想清楚，破解3DS是有风险的: 每次你修改系统的时候，都有可能会因为一个还未被发现的bug而使你的3DS变砖。这种情况很少见，但是仍然存在这种可能性，所以请确保你操作的时候完全按照本教程的步骤。**

本教程可以帮助你将一个完全没有修改过的装有完整系统软件的3DS变成一个arm9loaderhax破解过的自制系统（你将获得对机器的完全控制，包括往主界面安装软件）。

**有些用户会弄不清他们用的是什么设备。你可以在[这里](https://github.com/Plailect/Guide/wiki/Device-Info)找到各种3DS的照片。**

本教程适用于新3DS，老3DS和2DS，区域为欧版、日版或美版，固件版本在11.0.0及以下。

本教程利用arm9loaderhax，一种最新且最棒的引导自制固件的方法，只需启动时的几毫秒就能让你获得系统几乎全部权限，类似于Wii上面BootMii的作用。这么做的好处非常多，所以建议使用本教程来破解你的3DS，而不是其它那些依赖已经过时的软件（例如menuhax或rxTools）的教程。 （我们在9.2.0的升级教程中使用了rxTools，因为没有其它软件能支持非常旧的系统版本）

本教程将首先带你进入HomeBrew Launcher（自制程序启动器），降级到系统版本9.2.0以重新开启被禁用的ARM9内核漏洞，降级到系统版本2.1.0以便获得你的3DS所独有的OTP，还原系统版本到9.2.0，并安装arm9loaderhax和Luma3DS以最终永久破解SysNAND（真实系统），获得真正的自制固件。

**如果一切顺利，你不会丢失一开始拥有的任何数据（包括你的游戏、NNID、存档）**

中国版、韩版和台版的机器因为出厂时的最低系统版本就是4.X，OTP已经被锁，所以 *不能* 降级到更早的版本以便获取到OTP并利用arm9loaderhax。

因为本教程大部分时间都是在进行NAND导出和降级，多亏了3DS缓慢的处理器速度，整个破解过程会耗时 *好几个* 小时。

C、K和T区的机器可以暂时切换到U、E或J区，不过这超出了本教程的范围。

#### 版权信息
本教程由Plailect原创，依赖在[#Cakey on Freenode](http://webchat.freenode.net/?channels=%23Cakey)上优化的流程和开发的软件。没有他们本教程不会存在。请参加“致谢”部分查看完整名单。

我（majia67）发起做了翻译，并且我将负责主教程部分全部文字的翻译及定期更新工作。欢迎各位同行参与翻译和更新，并且本wiki目前开放编辑。请遵守Wiki开放编辑的规则，在进行修改之前严格核对原英文教程后再做必要的改动。

在此特别感谢以下同僚的帮助：
* [MelonGx](https://github.com/MelonGx)

本教程本着共享和帮助他人、降低知识获取难度的原则，允许自由转载，但是必须：
* 不修改本教程的任何内容
* 在文末附上本致谢部分及“致谢”一节中的全部内容
* 附上本教程的网址：https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/

否则视为侵权。


Sha256Sum | Zip压缩文档
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>