# 漫画分镜阅读器 · 更新包 / Comic Panel Reader · update packages

这个仓库只放「漫画分镜阅读器」桌面版的安装程序，没有源代码。

- 装好的 App 在「设置 → 检查更新」里读 `latest.json`，有新版本就下载这里的安装程序，装在原来的位置，覆盖旧版。
- 每个安装程序都用开发者的私钥签了名，App 只装签名对得上的版本。
- `releases/<版本号>/` 里是每个版本的安装程序和签名。
- 文件由发版本的脚本自动生成，不要手改。

This repository holds only the installers of the Comic Panel Reader desktop app, not its source code.

- An installed app reads `latest.json` under Settings > Check for updates. When there is a newer version, it downloads the installer from here and installs it over the old one.
- Every installer is signed with the developer's private key, and the app installs only versions whose signature matches.
- `releases/<version>/` holds each version's installer and its signature.
- The files are written by the release script. Do not edit them by hand.

© 2026 SkorpionP. All rights reserved.
