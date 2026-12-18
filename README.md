Cassell College 通知网页

一个基于 HTML、CSS 和 JavaScript 制作的 Cassell College 学院通知展示网页，支持通过 URL 参数动态修改收件人姓名和行动编号，并自动记录网页打开时的时间。

✨ 功能介绍

- 收件人自定义：通过 URL 参数 "name" 修改收件人姓名。
- 编号自定义：通过 URL 参数 "id" 修改行动专员编号。
- 自动时间显示：网页打开时自动获取访问者设备的本地时间。
- 时间固定：时间只在网页加载时获取一次，不会实时变化。
- 响应式布局：支持手机和电脑浏览器。
- 静态部署：无需服务器或数据库，可直接部署到 GitHub Pages。

🚀 使用方法

URL 参数

参数| 说明| 示例
"name"| 收件人姓名| 张三
"id"| 行动专员编号| SS1234567

示例链接

https://用户名.github.io/仓库名/?name=张三&id=SS1234567

打开网页后，通知中的收件人和编号会自动替换。

参数说明

仅修改姓名：

?name=张三

仅修改编号：

?id=SS1234567

同时修改：

?name=张三&id=SS1234567

中文参数支持 URL 自动解码。

📦 GitHub Pages 部署

1. 创建一个 GitHub 仓库。
2. 将网页文件重命名为 "index.html"。
3. 上传 "index.html" 到仓库根目录。
4. 进入仓库的 Settings → Pages。
5. 在 Build and deployment 中选择：
   - Source：Deploy from a branch
      - Branch：main
         - Folder：/ (root)
         6. 保存并等待 GitHub Pages 部署完成。

         部署成功后即可通过 GitHub Pages 地址访问。

         📁 项目结构

         Cassell-College/
         ├── index.html
         └── README.md

         ⚙️ 技术栈

         - HTML5
         - CSS3
         - JavaScript
         - GitHub Pages

         📄 许可

         本项目仅供学习、网页制作及个人演示使用。

         页面中的 Cassell College 校名、校徽及通知内容属于仿制展示素材，不代表真实学院或官方通知。
