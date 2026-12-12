每日计划助手（Android PWA 初版）

文件内容
- index.html：应用界面
- app.js：计划、打卡和应用打开时的提醒逻辑
- manifest.webmanifest：添加到主屏幕所需配置
- sw.js：离线缓存
- icon.svg：应用图标

如何安装到 Android
1. 将整个文件夹上传到支持 HTTPS 的静态网站托管服务（例如 GitHub Pages、Cloudflare Pages）。
2. 使用 Android 手机上的 Chrome 打开部署后的 HTTPS 地址。
3. 点击浏览器菜单（⋮）->“安装应用”或“添加到主屏幕”。
4. 按提示确认，桌面会出现“计划助手”图标。

重要限制
- 这不是 APK，不能直接点 ZIP 安装。
- PWA 的本地提醒仅在应用运行、页面保持打开时检查；Android 可能暂停后台页面，因此不能保证应用关闭后准时通知。
- 数据保存在本机浏览器 localStorage；清理站点数据会丢失记录。
- 周末“生成计划”是本地规则草案，不是 AI 自动理解；它按输入的目标拆分任务，并从你写出的第一个时间开始，每项暂排约一小时。可在“快速添加任务”中继续调整。
- 本版不连接 DeepSeek，也不需要 API Key。
