# 全能匣子热更新

安卓 App「全能匣子」（图片/视频/直播/漫画/小说/音乐）的热更新托管。

- `version.json`：当前热更新版本与页面地址，App 打开时自动检查
- `index.html`：App 界面与逻辑，热更新下载的就是它

发新版：更新 index.html，并把 version.json 的 version 抬高（如 1.1.1 → 1.2），
推送到 main 分支即可，用户打开 App 自动生效，不用重装。
