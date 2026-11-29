# 全才计划 · Creator Atlas

面向跨学科创造者的个人学习工作台。本站是纯静态网站，围绕学科知识树、精修课程、阶段清单、学习计划、专注室、章节阅读与资料库组织学习内容。

## 本地运行

在仓库根目录执行：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000。也可以直接打开 `index.html`；若浏览器限制本地脚本读取，建议使用静态服务器。

## 功能模块

- 学科知识树、节点详情、先修关系与搜索
- 精修课程、阶段清单与学习进度
- 学习计划与个人学习安排
- 专注室：番茄、深度工作、计时与倒计时
- 章节阅读、资料库与原始工作簿
- 个人课程映射、章节修订与资源修正
- 工作室草图与交互练习

## 技术与范围

- HTML、CSS、原生 JavaScript；无构建步骤
- p5.js 本地文件及对应许可证文件
- 不依赖服务器端 API；当前静态版本不提供账号体系或跨设备云同步

## GitHub Pages 部署

1. 打开仓库 **Settings → Pages**。
2. 在 **Build and deployment** 中选择 **Deploy from a branch**。
3. Branch 选择 `main`，目录选择 `/(root)`，点击 **Save**。
4. 等待 GitHub Pages 完成部署，页面地址会显示在 Pages 设置页。

## 本地检查

- 全部 JavaScript 文件通过 `node --check`。
- `index.html` 引用的 34 项本地 JS/CSS 资源均存在。
