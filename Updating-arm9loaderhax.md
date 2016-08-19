arm9loaderhax的安装实际上就是把一些payload文件安装到了你设备NAND的firmware分区中。而NAND是焊接在设备主板上的。这些payload文件几乎很少会被更新，它们存在的目的就是为了运行在SD卡上的`arm9loaderhax.bin`文件。而这个文件在本文中是用来启动Luma3DS的。

到目前为止arm9loaderhax本身只更新过一次。

老版本的arm9loaderhax（有时会简称“v1”，因为它使用了SafeA9LHInstaller v1安装）是[Delebile的最初实现](https://github.com/delebile/arm9loaderhax)的最新版本。

新版本的arm9loaderhax（有时会简称“v2”，因为它使用了SafeA9LHInstaller v2或FIRM81，这个版本使用了8.1的系统固件，为其他的payload文件节省出更多的空间）是[AuroraWright的修改版](https://github.com/AuroraWright/arm9loaderhax)。修改版基于[Delebile的最初实现](https://github.com/delebile/arm9loaderhax)。

（译者注：老版本使用的是9.2的系统固件，体积比8.1的大）

下面的这些步骤同时也会更新你的各种payload和AES key的数据库

#### 你需要的文件

* <a href="https://plailect.github.io/Guide/data_input_v2.torrent" target="_blank">data_input_v2.zip</a> ([镜像1](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)) ([镜像2](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* <a href="https://plailect.github.io/Guide/aeskeydb.torrent" target="_blank">aeskeydb.bin</a> ([镜像1](https://mega.nz/#!Y5UEyIJb!_FLHUUqjtfLaez8FNEM3tG7NHWrkkwmyj93ZNUeOUxI)) ([镜像2](https://drive.google.com/open?id=0BzPfvjeuhqoDTm5VZW1ZcHZ1NzQ))
* 最新版本的 [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
* 最新版本的 [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* 最新版本的 [Hourglass9](https://github.com/d0k3/Hourglass9/releases)
* 最新版本的 [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* 最新版本的 [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)

#### 操作指南

**对于下面的所有操作，覆盖所有SD卡中已经存在的文件**

2. 将 `aeskeydb.bin` 复制到SD卡的根目录下
7. 将Hourglass9 zip下的`Hourglass9.bin`解压到SD卡 `/luma/payloads` 目录下，并把 `Hourglass9.bin` 重命名为 `start_Hourglass9.bin`
7. 将EmuNAND9 zip下的`EmuNAND9.bin`解压到SD卡 `/luma/payloads` 目录下，并把 `EmuNAND9.bin` 重命名为 `y_EmuNAND9.bin`
7. 将Decrypt9WIP zip下的`Decrypt9WIP.bin`解压到SD卡 `/luma/payloads` 目录下，并把 `Decrypt9WIP.bin` 重命名为 `x_Decrypt9WIP`
3. 将SafeA9LHInstaller zip中的 `arm9loaderhax.bin` 解压到SD卡 `/luma/payloads` 目录下
4. 将 `/luma/payloads` 目录下的 `arm9loaderhax.bin` 重命名成 `down_safea9lhinstaller.bin`
5. 将 `data_input_v2.zip` 压缩包中的 `a9lh` 文件夹解压到SD卡的根目录下
6. 解压arm9loaderhax zip下的 `payload_stage1.bin` 和 `payload_stage2.bin` 到SD卡的 `a9lh` 目录下
7. 将你的SD卡插入3DS
8. 启动3DS并按住十字键的 `下`
9. 按 `select` 更新arm9loaderhax
10. 关机并将SD卡插入你的电脑
11. 删除SD卡根目录下的 `a9lh` 目录
12. 将 `down_safea9lhinstaller.bin` 从 `/luma/payloads` 目录删除
13. 将你的SD卡重新插入3DS并重启
