Language: **简体中文** | [繁體中文](README_zh-TW.md) | [English](README_en.md)

---
# homebrew-vchewing

## 简介

homebrew-vchewing是一个用于安装/卸载[唯音输入法](https://github.com/vChewing/vChewing-macOS)的Homebrew Cask。

此Homebrew Cask不包含唯音测试版，若希望使用测试版，请从[https://github.com/vChewing/vChewing-macOS/releases/](https://github.com/vChewing/vChewing-macOS/releases/)下载带有“pre-release”标记的版本。

## 关于旧版本的下载

4.1.2 版（含）以前的安装档案已全部下架，不再提供下载：Gitee 对每个仓库的 release assets 有配额限制，故清理了上述版本。

2027 年 2 月之后还会一并清理 5.1.2 版（含）以前的下载：那些版本的 PKG 安装包届时将无法正常安装（签发凭证的证书链到期），没有保留的必要。

## 版本

目前此Cask的更新方式为手动同步。即每次新版本发布，由我手动在此处更新版本号和sha256，因此在一些情况下（比如在睡觉、上学或旅游）可能无法第一时间更新。如果你发现下面的版本号和sha256在24小时内仍未更新的话，请通过[Issues](https://github.com/windwords/homebrew-vchewing/issues)提醒我。

[https://github.com/windwords/homebrew-vchewing/raw/master/sha256.txt](https://github.com/windwords/homebrew-vchewing/raw/master/sha256.txt)

## 使用

### 安装

```shell
brew tap windwords/vchewing
brew trust --cask windwords/vchewing/vchewing
brew install --cask vchewing
```

### 卸载

```shell
brew uninstall --cask vchewing
brew untap windwords/vchewing
```

## 许可证

在[GNU AGPL](https://raw.githubusercontent.com/windwords/homebrew-vchewing/master/LICENSE.txt)下发布。
