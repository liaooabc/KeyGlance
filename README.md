# KeyGlance

双击 ⌘，把当前 App 的全部快捷键铺在屏幕上。macOS 26 原生，Liquid Glass 面板。

![KeyGlance](docs/hero.png)

## 功能

- 双击 ⌘ 唤出 / 收起；Esc 关闭，点击面板外也关闭
- 菜单栏图标：左键开关面板，右键出菜单（关于 / 设置 / 退出）
- 面板内直接输入搜索；首列「常用」按使用频率排序
- 触发键可改为 ⌃ / ⌥ / ⇧，双击间隔可调
- 按菜单分组、等宽列排版：快捷键在左，标题在右
- 「系统」分区收录调度中心、聚焦、截屏等系统级快捷键
- 设置内可检查更新、下载安装并重启；自动检查默认开启，自动安装默认关闭

## 下载

- [最新版（Apple 芯片）](https://github.com/liaooabc/KeyGlance/releases/latest)，解压后把 App 拖进「应用程序」
- 首次打开需按住 Control 点图标 › 选「打开」（未上架商店，只有临时签名）
- 需授予辅助功能权限：系统设置 › 隐私与安全性 › 辅助功能 中勾选 KeyGlance，否则读不到其他 App 的菜单。只读取菜单内容，不记录输入
- 要求：macOS 26.0 及以上，Apple 芯片（arm64）

## 自己编译

```bash
./build.sh            # 输出 build/KeyGlance.app
./build.sh --install  # 并安装到 /Applications
```

## 实现

技术细节与实现笔记见 [docs/NOTES.md](docs/NOTES.md)。

## 反馈

问题与建议提交到 [Issues](https://github.com/liaooabc/KeyGlance/issues)。

## 许可

[PolyForm Noncommercial License 1.0.0](LICENSE)：个人使用免费；不得用于商业目的，也不得作为商业产品或收费服务的一部分分发。商业授权请联系 195864606@qq.com。
