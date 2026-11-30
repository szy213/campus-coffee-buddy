# AI 咖啡搭子 · 完整网页源码

## 文件说明
- index.html：页面结构与文字。
- style.css：全部样式、咖啡杯插画和手机端适配。
- app.js：场景选择、偏好识别、规则推荐、人格卡编辑与 PNG 下载、分享、体验券和反馈。
- .nojekyll：GitHub Pages 静态托管配置。

所有插画由 HTML/CSS 绘制，没有遗漏的外部图片或字体文件。无需安装依赖，不需要 API 密钥，未接入大模型。

## 本地打开
解压后双击 index.html 即可体验。浏览器对本地文件的剪贴板、分享功能可能有限制；在线部署后使用 HTTPS 可获得完整体验。
也可以在本文件夹运行 python3 -m http.server 8000，然后访问 http://localhost:8000。

## 部署到 GitHub Pages
1. 在自己的 GitHub 账号下新建公开仓库，例如 ai-coffee-buddy。
2. 将本文件夹中的文件上传到仓库根目录，使 index.html 直接位于根目录。
3. 打开 Settings → Pages。
4. Source 选择 Deploy from a branch，Branch 选择 main，目录选择 / (root)，点击 Save。
5. 等待部署完成，在 Pages 页面打开 GitHub 提供的网站链接。

## 修改入口
修改网页文字：index.html。
修改颜色和布局：style.css 开头的颜色变量及对应样式。
修改示例饮品、场景、推荐逻辑：app.js 中的 drinks、scenes 和 candidates。

商品、配方、价格及优惠为演示数据。偏好和体验券状态仅保存在本次浏览器会话，不上传服务器。
