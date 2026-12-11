# 凉宫春日小说阅读工作台（GitHub Pages 纯净版）

一个零依赖、手机/电脑通用的《凉宫春日》轻小说阅读工作台（纯前端阅读器，**不含任何版权小说正文与官方插画**）。

## 核心功能
- 全系列 22 部书目导览（正篇 13 卷 + 官方秘话/设定集 + 7 篇经典短篇）与故事时间线
- **看到哪儿了**进度看板：精确记录章节、段落与停留文字，支持 JSON 跨设备备份恢复
- **💖 虚凉糖点馆**：精选 8 大虚凉名场面与 B 站视频直达，支持自定义收藏
- **离线本地解析**：支持直接在手机或电脑浏览器中导入你自己的 `.txt` / `.epub` / `.docx` 电子书，正文仅存于当前设备 IndexedDB，离线可看

## 30 秒部署到 GitHub Pages
1. 在 GitHub 新建一个公开空仓库（例如 `haruhi-reader`）。
2. 在本目录执行：
   ```bash
   git remote add origin https://github.com/<你的用户名>/haruhi-reader.git
   git push -u origin main
   ```
3. 打开仓库 **Settings → Pages → Branch 选择 `main` / `/ (root)` → Save**，等待约 1 分钟即可在手机打开 `https://<你的用户名>.github.io/haruhi-reader/`。
