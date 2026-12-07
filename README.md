# iG / NEXT V1.1
独立求职企划，非 iG 官方项目。

## 部署（GitHub Pages）
1. 解压 ZIP；在 GitHub 创建公开仓库 `ig-next`。
2. 将压缩包内的文件上传到仓库根目录（index.html 必须在根目录）。
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
4. 从 Pages 设置页面打开 GitHub 提供的实际站点网址。若用户名为 shellyli999、仓库名为 ig-next，预计网址为 https://shellyli999.github.io/ig-next/ （未部署、未验证）。

## 本地使用
解压后双击 index.html，或在文件夹内执行 `python3 -m http.server 8000` 并访问 http://localhost:8000 。建议 Chrome/Edge/Safari 最新版本。静态文件无付费 API、无构建步骤。

## 功能及限制
- Strategy 十章企划；Workspace 八个工作空间。示例数据为模拟，个人空间独立。
- 工作记录使用 localStorage（不是 IndexedDB），不跨设备同步；请定期导出 JSON 备份。不要录入真实敏感信息。
- Excel 支持常规 .xlsx 第一个工作表和 UTF-8 CSV，不支持旧 .xls、加密文件或全部 Excel 特性。
- 资料链接保存在企划内；作者观察与原创策略不视作行业定量结论。无实时舆情抓取、无后台账号数据。
- 外部视觉作品集链接可在运营中心设置；本地设置不会自动同步给访客。如需全站默认链接，需修改源文件。

## 测试记录
Chromium 内嵌源文件渲染：10 个 Strategy 页面与 8 个 Workspace 页面均渲染、无 JS 页面异常；390px 首页无横向溢出。核心测试：新增/编辑反馈、任务冲突、CSV 导入、XLSX 导出及回读通过；XLSX 由 openpyxl 独立读取通过。存储读写和空间隔离使用模拟 localStorage 验证，真实浏览器持久化、正式 URL 访问及所有交互未完整验证。测试环境禁止直接导航到本地 URL；没有部署至 GitHub，也没有重新核验所有外部链接。

## V1.1 视觉升级
冷银黑白视觉、抽象 iG 字母轮廓、独立斜线标识（非官方 Logo）、章节标题、导航、数据卡片及工作台视觉更新。保留 V1.0 数据键及企划正文。升级同一部署地址前建议备份数据。
本轮 Chromium 以内嵌源文件及模拟 localStorage 检查全部 18 个页面和 390px 首页，无 JS 页面错误及文档横向溢出；未重新执行所有业务功能测试或线上部署验证。
