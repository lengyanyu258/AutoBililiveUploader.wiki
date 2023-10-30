# 说明

Welcome to the AutoBililiveUploader wiki!

## 前言

由于开发尚未完成，所以未提供 README.md 文件（明年才有空去完成它），

本来只想着目前先自己用才故意搞得这么简陋（想要劝退路人），没想到还真有人顶着简陋的仓库建设也要用（手动捂脸），

被询（催）问后才有了这篇 Wiki（不过他尝试了下最后好像 _並没有_ 采用，**焯！**.gif），所以先在这儿写一下尝试使用的大致步骤（以我自己配置的环境举例）……

该脚本是在 Windows 下用的（需要搭配 WSL1 子系统），开机自动在 WSL 1 下监视目录（录播姬为 Windows 版），在 Windows 环境下利用 GPU 加速压制，最后在 WSL 1 下将文件上传到阿里云盘。

_声明：使用本脚本**无需**注明脚本来源，且完全可以投为自制（毕竟也是拿自己的显卡压制得来的），投自制时请确保不会与主播的利益产生冲突（征得同意或是主播不在意，或者让主播自己拿压制后的视频去投稿）_

## 步骤

如果不需要自动运行，而是每次自己主动运行，则不必管 `Starup.vbs` 等脚本，安装好 `Poetry` 后在 WSL 1 下直接命令行操作即可

如果需要每次开机自动启动、自动压制、自动上传等，需要进行如下配置：

1. 在 Windows 下安装 WSL 1 子系统，比如 Debian（注意子系统版本是 1，不是 2）

    WSL 1 的优势是可以直接与 Windows 文件系统直接交互，不需要进行转换，而 WSL 2 相当于是虚拟机，与 Windows 下的录播姬目录交互时需要传输转换。如果需要跨系统监视目录（比如 Linux 下监视 Windows 目录），就必须用 WSL 1 而不是 WSL 2。

    如果要用 WSL 2，那么需要监控的目录应该为 WSL 2 中的目录，所以你应该使用 Linux 版的录播姬（CLI 版）。

    ```powershell
    # 启用 WSL 功能（管理员模式下打开命令行，需要重新启动）
    Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
    # 重启完成后安装 WSL 1 子系统，比如 Debian
    wsl --update; `
        wsl --set-default-version 1; `
        wsl --install Debian
    ```

2. 在 Windows 下安装 FFmpeg 软件，用来利用 Windows 下的显卡进行加速压制（WSL 1 无法直接调用显卡）

    ```powershell
    # `管理员`模式下打开命令行安装：
    winget install --source winget --exact --id Gyan.FFmpeg --name 'FFmpeg'
    ```

3. 在 WSL 1 系统下创建好 `~/.cache/cron` 目录和 `~/.config/aliyunpan` 目录（*如果有上传至网盘的需求）

    ```shell
    # 存放 crontab 程序运行时我们自己想要它输出的 log 文件
    mkdir -p ~/.cache/cron
    # 存放 aliyunpan 程序的配置文件（*如果有上传至网盘的需求）
    mkdir -p ~/.config/aliyunpan
    # 存放 Python 脚本输出的日志文件
    mkdir -p ~/.cache/nohup
    ```

4. （*如果有上传至网盘的需求）在 WSL 1 系统下安装并配置好阿里云盘的命令行工具：[aliyunpan](https://github.com/tickstep/aliyunpan)

    完成命令行工具下的[登录](https://github.com/tickstep/aliyunpan#%E7%99%BB%E5%BD%95)，并设置好定时[刷新 RefreshToken](https://github.com/tickstep/aliyunpan/blob/main/docs/manual.md#%E5%88%B7%E6%96%B0token)。由于每天开着电脑挂着录播姬，所以我自己设置成每 5 小时刷新一次（在 `crontab -e` 下编辑）：

    ```shell
    0 */5 * * * date > /home/shawn/.cache/cron/aliyunpan.log 2>&1 && export ALIYUNPAN_CONFIG_DIR=/home/shawn/.config/aliyunpan && /home/shawn/go/bin/aliyunpan token update >> /home/shawn/.cache/cron/aliyunpan.log 2>&1
    ```

    将上面的 `shawn` 换成你自己的用户目录名称，`aliyunpan` 的绝对路径 `/home/shawn/go/bin/aliyunpan` 换成你自己安装好的绝对路径，注意，必须是**绝对路径**

    由于我擅自将 `aliyunpan` 的配置目录设置到了 `~/.config/aliyunpan`，所以需要在 `~/.profile` 文件下添加一行：`export ALIYUNPAN_CONFIG_DIR="$HOME/.config/aliyunpan"`，使得每次登录进子系统时 `aliyunpan` 程序能够使用相同的配置

5. 在 WSL 1 系统下安装 Python 包管理器：[Poetry](https://python-poetry.org/docs/#installation)

6. 在 Windows 下右键『开始菜单』->『运行』，输入 `shell:startup`，打开开机自启动目录，将仓库里的 `Startup.vbs` 放到这里来，让它在每次打开电脑时自动登录 WSL 1 子系统并执行用户目录下的 `init.wsl` 脚本。

    注意，在 `Startup.vbs` 脚本中的 `debian` 和 `shawn` 换成你自己的 WSL 1 子系统名称与用户名称

7. 将仓库里的 `init.wsl` 脚本复制到 WSL 1 子系统目录下，比如：`/home/shawn/init.wsl`

    - 在 WSL 1 子系统中安装 `ffmpeg` 程序：

        ```shell
        sudo apt install ffmpeg
        ```

    - 安装 `unbuffer` 程序所在的 `expect` 程序包

        ```shell
        sudo apt install expect
        ```

        如果你是在 `conda` 或 `micromamba` 环境下安装的 `poetry`，那么请用 `conda install expect` 或 `micromamba install expect`

8. 我自己的 Python 仓库存放在 Windows 下的 `D:\Users\Shawn\Source\Repos\lengyanyu258\AutoBililiveUploader` 目录，所以在 `init.wsl` 脚本里是 `/mnt/d/Users/Shawn/Source/Repos/lengyanyu258/AutoBililiveUploader`，这里需要将 `init.wsl` 脚本里的目录地址修改成与你克隆的仓库所在目录地址一致。

9. 同样的道理，修改脚本里的 `poetry` 程序所在路径：`/home/shawn/.conda/bin/poetry` 和需要监控的录播姬目录路径：`/mnt/g/BililiveRecorder/347695154-12539113-千灯盏Y`（在 Windows 下是 `G:/` 盘，在 WSL 1 下是 `/mnt/g/`）

    `init.wsl` 脚本里的 ``/home/shawn/.cache/nohup/`date +%F_%H-%M-%S`.log`` 是该脚本的重定向输出日志文件，将 `shawn` 修改为你自己的用户名称。由于每次运行都会产生日志文件，所以需要定时清理它，这里我设置成每天 0 时 0 分清理 14 天以前的日志文件（在 `crontab -e` 下编辑）：

    ```shell
    0 0 * * * date > /home/shawn/.cache/cron/find.log 2>&1 && find /home/shawn/.cache/nohup -name "*.log" -mtime +14 >> /home/shawn/.cache/cron/find.log 2>&1 && find /home/shawn/.cache/nohup -name "*.log" -mtime +14 -exec rm {} \;
    ```

    同样，你需要将上面的 `shawn` 修改为你自己用户的名称。

    而 `init.wsl` 脚本里 `sudo service cron start` 就是每次开机时自动运行 `Startup.vbs` 时执行的启动定时服务的命令（让前面通过 `crontab -e` 下编辑配置的定时任务启动并生效）

10. 在克隆下来的 Python 脚本仓库目录下『按住 Shift + 右键』，选择『在此处打开 Linux shell』，安装 Python 脚本的依赖：

    ```shell
    # 进入 poetry 虚拟环境
    poetry shell
    # 安装项目依赖
    poetry install
    ```

11. 在 `init.wsl` 脚本里的 Python 脚本启动参数是 `python gen_bililive_replay.py -u -a <需要监控的目录>`，`-u` 是上传到网盘，`-a` 是既生成无弹幕版本视频文件（将录播姬录制的多个 flv 文件合并成 1 个 mp4 文件）又生成带弹幕与底部弹幕热度栏的视频文件

    - 如果只需要弹幕版的视频文件则将 `-a` 修改成 `-dv` 即可。
    - 如果你不需要上传，只需要自动压制，则不必加 `-u` 参数
    - 一般的网页版上传大小限制为 8GB，如果你能够上传更大的文件的话，可以加 `-nl` 参数，这样压制视频时会直接采用 `-cq 28` 而不会进行码率上的限制

12. （*如果有上传至网盘的需求）在 `init.wsl` 脚本里 `<需要监控的目录>` 是 `/mnt/g/BililiveRecorder/347695154-12539113-千灯盏Y`，所以需要在阿里云盘的根目录底下提前创建好 `/BililiveRecorder/347695154-12539113-千灯盏Y` 目录（貌似不建也行，`aliyunpan` 会自动在网盘上创建缺失的目录）。

13. 克隆 [DanmakuFactory](https://github.com/hihkm/DanmakuFactory) 仓库，并仿照之前的操作在此目录下打开 Linux shell，然后 `make` 编译生成最新版的 Linux 程序。

14. 在 `gen_bililive_replay.py` 文件内，将 `/mnt/d/`、`Users/Shawn/Source/Repos/hihkm/DanmakuFactory` 等路径修改为你自己克隆后的仓库目录地址。

    - 你可以自己在 Python 脚本中修改 `DanmakuFactory` 等程序或脚本的参数，以及 `graph_heat_color`、`graph_normal_color` 等参数的值（比如修改为主播的应援色）

15. 大功告成！

    录制一段长度十几秒的小文件，测试一下脚本是否能正常运作：

    ```shell
    # 在 Python 脚本目录下打开 Linux shell（WSL 1 环境）
    # 进入 Poetry 虚拟环境
    poetry shell
    # -nw 即 no_watch，不进行目录监控，立即生成输出
    # *进行上传至网盘的测试
    python gen_bililive_replay.py -nw -u -a "/mnt/d/Shawn/Videos/BililiveRecorder/63231-33989-泛式/20230610_205956-手游-其他手游-周 六 杂 谈 回"
    # 如果不需要进行上传至网盘的测试，则直接运行
    python gen_bililive_replay.py -nw -a "/mnt/d/Shawn/Videos/BililiveRecorder/63231-33989-泛式/20230610_205956-手游-其他手游-周 六 杂 谈 回"
    ```

## 其他

注意，由于 Python 脚本中检查主播修改标题时采用的是视频目录名称开头的开播时间进行判断：

```python
# 如果只是修改了标题
if new_active_dir.name.split("-")[0] == active_dir.name.split("-")[0]:
    # 继续监控目录
    pass
else:
    # 压制视频
    pass
    # 压制完毕后再监控新的目录
```

所以在录播姬的配置文件中，需要将 flv 录制文件名格式做出相应的设置，以下为我自己的设置作为参考：

```jsonc
{
    # ...,
    "FileNameRecordTemplate": {
        "HasValue": true,
        "Value": "{{ uid }}-{{ roomId }}-{{ name }}/{{ json.room_info.live_start_time | time_zone: 'Asia/Shanghai' | format_date: \"yyyyMMdd_HHmmss\" }}-{{ areaParent }}-{{ areaChild }}-{{ title }}/{{ \"now\" | time_zone: \"Asia/Shanghai\" | format_date: \"yyyyMMdd_HHmmss_fff\" }}-{{ qn | format_qn }}-{{ partIndex | format_number: \"000\" }}.flv"
    },
    # ...
}
```

该脚本仅为开发版，具体的改造升级工作将在明年才开始，在这期间可能会遇到一些问题，有可能我不会及时回复，请多见谅

_再次声明：使用本脚本**无需**注明脚本来源，且完全可以投为自制，投自制时请确保不会与主播的利益产生冲突_
