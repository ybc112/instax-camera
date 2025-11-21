# Creamy Instax Cam 📷✨

奶油质感拍立得相机 - 超拟真 3D 相机设计

## 功能特性

- 🎨 **超拟真相机外观**：CSS 3D 艺术打造的奶油质感机身
- 📸 **三种滤镜**：Sweet 甜美粉、Cool 清冷蓝、Mono 黑白
- 🎀 **随机装饰**：自动添加可爱贴纸和胶带
- 🔊 **音效反馈**：Web Audio API 模拟快门声和出纸马达声
- 📳 **触感反馈**：震动模拟真实拍照体验
- 🖼️ **拖拽排列**：自由摆放照片墙
- 📱 **PWA 支持**：可安装为原生 APP
- 🌓 **前后摄像头切换**

## 在线访问

部署后访问：`https://你的域名.vercel.app`

## 打包成 APK

### 方法一：PWABuilder（推荐）

1. 部署到 Vercel 后，访问 https://www.pwabuilder.com
2. 输入你的网站地址
3. 点击 "Package For Stores"
4. 选择 "Android" → "Generate"
5. 下载 APK 文件

### 方法二：使用 Capacitor

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init
npx cap add android
npx cap sync
npx cap open android
```

## 图标文件

需要准备两个图标文件：
- `icon-192.png` (192x192)
- `icon-512.png` (512x512)

可以使用在线工具生成：https://realfavicongenerator.net
