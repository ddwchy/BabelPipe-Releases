# BabelPipe · 游戏汉化工具

在 Windows 上用本地模型翻译游戏对白、选项和菜单。可以预先汉化支持的游戏，也可以在游玩时使用实时翻译、截图翻译或剪贴板翻译。

**[下载 Windows x64 版](https://github.com/ddwchy/BabelPipe-Releases/releases/latest)**　·　[更新记录](CHANGELOG.md)　·　[反馈问题](https://github.com/ddwchy/BabelPipe-Releases/issues)

![快速汉化界面，示例数据](active.png)

## 第一次使用

1. 在 Releases 的 Assets 下下载名称以 BabelPipe- 开头、以 -win-x64.zip 结尾的文件。请完整解压到有写入权限的新目录，再运行 BabelPipe.Host.exe。
2. 打开「设置 → 服务与模型」，下载或导入翻译模型。模型和游戏不随压缩包提供。模型就绪后可离线翻译。选择外接 API 会将待翻译文本发给所配置的服务。
3. 退出游戏并备份存档，把游戏文件夹或启动程序拖入「快速汉化」。核对识别结果和将要修改的文件，再开始汉化。多个游戏可在任务中心排队。
4. 汉化完成后从 BabelPipe 启动游戏。想恢复原文时，先退出游戏，再用部署该游戏的版本执行「一键还原」。保留原始备份与部署记录。

## 支持的游戏

| 方式 | 常见引擎 |
| --- | --- |
| 离线汉化 | RPG Maker 2000、2003、XP、VX、VX Ace、MV、MZ，部分 Wolf RPG 3.x、KiriKiri、Godot 4 |
| 实时翻译 | 部分 Unity、Ren’Py 游戏 |
| 辅助翻译 | 截图识别、剪贴板和手动输入 |

具体支持取决于封包、字体和脚本。2000／2003 请通过 BabelPipe 启动 EasyRPG Player 查看译文。遇到不支持的游戏，可尝试截图翻译。

<details>
<summary>查看模型设置示例</summary>

![服务与模型设置](group0.png)

</details>

## 更新与反馈

从 0.13.0 升级到 0.13.1 需要手动下载一次。请先结束任务、退出旧版，将新版解压到独立文件夹。不要覆盖旧目录或删除模型、存档和备份。从 0.13.1 起可点击左下角的版本号，再选择「检查更新」。启动检查默认关闭。发布包的 update.json 和 update.json.sig 由软件自动读取。

反馈时请提供软件版本、游戏引擎和复现步骤，隐去个人路径和账号信息。请勿上传游戏文件、存档、密钥或包含原文的完整日志。

本仓库用于分发 Windows 版本和发布说明。第三方组件说明见压缩包内的 licenses 目录。需要随包 EasyRPG 组件的对应源码时，可通过 Issues 注明版本和组件名称。

