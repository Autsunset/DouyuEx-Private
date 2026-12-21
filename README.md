# DouyuEx 独立维护版

斗鱼直播间增强脚本，适用于脚本猫（ScriptCat）和油猴（Tampermonkey）。

## 安装和更新

打开 [DouyuEx.user.js](https://raw.githubusercontent.com/Autsunset/DouyuEx-Private/main/DouyuEx.user.js)，在脚本管理器里安装或覆盖现有版本，然后刷新直播间。沿用旧版脚本名和命名空间，覆盖安装会保留已有设置。

旧版关闭了自动检查更新。覆盖安装后，请在脚本管理器里确认已为此脚本开启更新检查。之后脚本管理器会从 GitHub 检查版本并下载新脚本。

## 发布

修改完成后，同时提高 `DouyuEx.user.js` 和 `DouyuEx.meta.js` 的 `@version`，并更新脚本中的版本显示 `Ri`。把两个文件放在同一提交推送到 `main`。如果改了其他元数据，也请同步两个文件的头部。

原项目由小淳（qianjiachun）维护。[上游 DouyuEx](https://github.com/qianjiachun/douyuEx) 声明使用 MIT 许可。[许可文本](LICENSE)。脚本内的第三方组件和素材保留各自的授权说明。
