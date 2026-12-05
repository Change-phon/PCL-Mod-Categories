# PCL Mod 分类修改版 2.99.0.1

第三方基于 PCL 的修改版，不是官方版本，请勿将其当作官方发布反馈问题。

## 功能

- Mod 管理按分类分组，可新建、重命名、改色、删除分类
- 右键 Mod 移动到分类
- 原版 / 新增来源筛选
- 删除原版 Mod 保留墓碑记录
- 自动墓碑开关默认关闭
- 分组头右键可重建基线

分类只写入 `%APPDATA%\PCL\ModCategories\<版本名>.json`，不移动 `mods` 文件夹，不改变 Mod 加载方式。

## 使用

1. 解压压缩包
2. 运行 `Plain Craft Launcher 2.exe`
3. 打开任意版本的「版本设置 → Mod 管理」

需要 Windows 和 .NET Framework 4.8。建议单独放在一个文件夹，不要覆盖正在使用的 PCL；如果覆盖，请先备份原 exe 和 PCL 配置。

## 来源

- 源码仓库：https://github.com/Change-phon/PCL-Mod-Categories
- 构建提交：`c3b9cc3`
- 原始修改分支：https://github.com/Change-phon/PCL/tree/feat/mod-categories
- 上游 issue：https://github.com/Meloong-Git/PCL/issues/9613
- 上游 PR：https://github.com/Meloong-Git/PCL/pull/9612

## 许可与署名

- PCL 作者：龙腾猫跃
- 赞助：https://meloong.com/afd/a/LTCat
- 动态：https://space.bilibili.com/11343203/dynamic

本修改版保留 PCL 原《PCL 分发有限许可》，完整文本见源码仓库中的 `LICENCE`。这是固定版本的构建，不包含 PCL 后续更新，也不保证兼容其他 PCL 版本；PCL 自动更新可能会覆盖修改版文件。

SHA-256：`796fc8652531d31d4118f62a389aa71bf644b1a474aa2f7bb2ccb590b86d47a1`
