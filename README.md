# PCL Mod 分类修改版

**版本 2.99.0.1** · 第三方基于 PCL 的修改版，不是官方版本。

本仓库只发布我们自己的构建，不做其他 PCL 版本的兼容。PCL 的著作权归龙腾猫跃等原作者所有，使用和分发请遵守仓库内的 [LICENCE](LICENCE)。

![Mod 分类界面](docs/category.png)

## 功能

- Mod 管理按分类分组，可新建、重命名、改色、删除分类
- 右键 Mod 移动到分类
- 原版 / 新增来源筛选
- 删除原版 Mod 后保留墓碑记录
- 自动墓碑默认关闭
- 分组头右键可重建基线

分类只写入 `%APPDATA%\PCL\ModCategories\<版本名>.json`，不移动 `mods` 文件夹里的文件，不改变 Mod 加载方式。

## 下载与使用

前往 [Releases](https://github.com/Change-phon/PCL-Mod-Categories/releases) 下载 `PCL-Mod-Categories-2.99.0.1.zip`。

1. 解压到一个独立文件夹
2. 运行 `Plain Craft Launcher 2.exe`
3. 打开任意版本的「版本设置 → Mod 管理」

需要 Windows 和 .NET Framework 4.8。不要直接覆盖正在使用的 PCL；如果覆盖，请先备份原 exe 和 PCL 配置。

## 源码

本仓库包含修改版完整源码快照，`MeloongCore` 已展开为普通目录，不需要再拉子模块。

- 原始修改分支：https://github.com/Change-phon/PCL/tree/feat/mod-categories
- 对应提交：`9ba0a23`
- 上游 issue：https://github.com/Meloong-Git/PCL/issues/9613
- 上游 PR：https://github.com/Meloong-Git/PCL/pull/9612

构建使用 `Plain Craft Launcher 2.sln`，需要 .NET Framework 4.8 和 MSBuild（Visual Studio 2022 或 Build Tools）。Release 配置、Any CPU 平台。

## 许可与署名

- PCL 作者：龙腾猫跃
- 赞助：https://meloong.com/afd/a/LTCat
- 动态：https://space.bilibili.com/11343203/dynamic

本修改版保留 PCL 原《PCL 分发有限许可》，完整文本见 [LICENCE](LICENCE)。这是非官方构建，请勿把问题反馈到 PCL 官方仓库。
