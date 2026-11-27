# Jelu for TOS

Jelu is a self-hosted book library and reading tracker. Install the package for your NAS architecture on TOS 7 with Docker Engine. Open Jelu from the TOS desktop or visit `http://<NAS IP>:19190` on a trusted network. Create the first administrator on the setup screen, sign in, and add books manually or import a supported catalogue.

TOS application data mounted at `/database`, `/files/images`, `/files/imports` and `/config` holds the SQLite database, search index, uploaded images, imports and optional settings. Stop the application before backing up its data. Jelu runs as UID and GID 1000 and writes to the directories prepared by TOS. For remote access, use a trusted HTTPS reverse proxy.

[Upstream documentation](https://bayang.github.io/jelu-web/) · [Upstream MIT license](https://github.com/bayang/jelu/blob/v0.88.4/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

Jelu 可以在 NAS 上管理个人书库、阅读进度和书评。请在安装了 Docker Engine 的 TOS 7 上选择对应架构的安装包。从桌面打开应用，或在可信网络访问 `http://<NAS IP>:19190`。首次进入时创建管理员，登录后可手动添加书籍或导入已有书单。

SQLite 数据库、封面、导入文件与可选配置保存在 TOS 应用数据目录。备份前先停止应用。外网访问请配置可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
