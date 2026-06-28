# 随心看单

一个无需后端的个人书单与影单管理 PWA。数据保存在当前浏览器的 LocalStorage 中，支持搜索、标签、收藏、阅读状态、进度、拖拽排序、大转盘、JSON 备份与合并导入。

## 文件

- `index.html`：完整应用
- `manifest.json`：PWA 应用信息
- `service-worker.js`：离线缓存
- `README.md`：部署与使用说明

## 本地使用

直接双击 `index.html` 可以使用书单、影单和 LocalStorage 等核心功能。

PWA 安装和离线缓存需要通过 `http://localhost` 或 HTTPS 访问。可在项目目录运行：

```bash
python -m http.server 8080
```

然后打开 `http://localhost:8080/`。

## 部署到 GitHub Pages

1. 创建一个 GitHub 仓库，把四个文件放在仓库根目录并推送。
2. 打开仓库的 `Settings` → `Pages`。
3. 在 `Build and deployment` 中选择 `Deploy from a branch`。
4. 选择 `main` 分支和 `/ (root)`，保存并等待部署完成。
5. 使用 GitHub Pages 提供的 HTTPS 地址访问。

## 部署到 Netlify

1. 登录 Netlify，选择 `Add new site` → `Deploy manually`。
2. 将包含四个文件的项目文件夹拖入上传区域。
3. 部署完成后使用 Netlify 提供的 HTTPS 地址访问。

也可以连接 GitHub 仓库。此项目不需要构建命令，发布目录填写仓库根目录即可。

## 部署到 Vercel

1. 登录 Vercel，选择 `Add New` → `Project`。
2. 导入保存本项目的 GitHub 仓库。
3. Framework Preset 选择 `Other`，不填写 Build Command。
4. Output Directory 保持默认的项目根目录，然后部署。

## 添加到手机桌面

### Android Chrome

通过部署后的 HTTPS 地址打开页面，点击页面右上角的“备份”，如果浏览器支持，会出现“添加到桌面”按钮。也可以使用 Chrome 菜单中的“安装应用”或“添加到主屏幕”。

### iPhone / iPad Safari

使用 Safari 打开部署地址，点击底部“分享”按钮，选择“添加到主屏幕”，再点击“添加”。iOS 不会显示页面内的自动安装按钮，这是系统限制。

### 电脑浏览器

Chrome 或 Edge 打开部署地址后，可点击地址栏右侧的安装图标，也可以在“备份与恢复”面板中点击“添加到桌面”。

## 数据备份与恢复

数据只保存在当前浏览器中，不会自动同步到其他设备。建议每月点击右上角“备份”，导出 JSON 文件。

导入 JSON 时会按名称去重并合并：

- 不删除当前数据
- 不覆盖当前项目的已读、收藏和排序状态
- 为已有项目补充空白资料与新标签
- 添加备份中存在、当前列表中没有的项目

更换设备、浏览器或清除浏览器数据前，请务必先导出备份。

## 离线说明

首次通过网络成功打开后，Service Worker 会缓存应用核心文件。之后即使离线，也可以打开应用并使用本地数据。外部封面图片只有在浏览器已缓存时才可能离线显示，但不影响清单功能。
