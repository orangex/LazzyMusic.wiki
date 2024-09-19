# 注意⚠️

1. 目前在服务端退出时才会将配置写到文件，因此配置文件只有在第一次退出过服务端后才会出现。同样因为在程序退出时会将配置写入文件，所以为了避免先编辑的配置被覆盖，请退出服务端程序后再修改配置文件。
2. 部分配置可以通过客户端操作完成，或通过 windows/mac 托盘菜单来操作完成，无须自行改动配置文件。


# 配置文件路径

配置文件 config.yaml 位于 LazzyMusicData 文件夹下。
- 对于 windows 和 mac, LazzyMusicData 文件夹位于用户 Home 目录下的 Music 目录下， **你还可以通过托盘图标右键快捷前往该路径**。
- 对于 Docker LazzyMusicData 文件夹位于你自行挂载的 /data 目录下。



# 配置内容
```yaml
general:
    # 开机自启动。该配置项对于 Docker 无效
    enable_autostart: true
library:
    # 对于导入的本地音乐文件，是否自动重命名（重命名格式为歌名 - 歌手）
    auto_rename_importing_files: false
    # 音乐库文件夹, 默认为 LazzyMusicLibrary，与上文提到的 LazzyMusicData 同级。该配置项对于 Docker 无效
    directory: /
    # 自动扫描（音乐库文件夹和订阅）的间隔，分钟
    scanning_interval: 30
network:
    # 自动开启端口转发， 关于端口转发详见 Q&A
    auto_port_forwarding_enabled: false
    # 是否开启代理（下载 youtube 音源用）
    enable_proxy: false
    # 代理地址
    proxy: ""

```