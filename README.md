# 光伏学徒手册 PWA v0.1.0

## 第一版功能
- 每日学习记录：日期、分类、主题、学习总结、公式、疑问、错题、下一步计划
- 新增、编辑、删除；全文搜索；分类筛选
- IndexedDB 本地持久化
- JSON 导出与导入备份
- PWA 主屏幕安装与 Service Worker 离线缓存

## 重要数据说明
当前没有账号系统和自动云同步。数据保存在当前浏览器/设备。清除网站数据、卸载或换手机前请先导出 JSON 文件，并保存到 iCloud Drive、OneDrive 或电脑。

## Windows 本地预览
安装 Python 后，在项目目录 PowerShell 执行：
`py -m http.server 8000`
访问 `http://localhost:8000`。也可用 VS Code Live Server。不要直接双击 HTML 文件。

## iPhone 安装
PWA 需要 HTTPS 托管地址。可部署到 GitHub Pages、Netlify 或 Cloudflare Pages。iPhone 用 Safari 打开 HTTPS 地址，点分享按钮，选择“添加到主屏幕”。

## 后续版本
v0.2：登录与云端同步；v0.3：照片附件、标签、复习提醒、分享笔记。上线云同步前会明确隐私、费用和恢复策略。
