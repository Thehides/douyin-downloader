# 抖音视频下载助手 — Android 测试构建

本仓库用于从固定版本的开源原生安卓项目 [DYDownloader](https://github.com/halcyra/DYDownloader) 生成个人测试 APK，不是独立原创下载引擎。上游许可为 GPL-3.0，保留版权与许可证。

源码版本：[`8ec1fecc093ebd5eb5df0bd9e380653eed4b5445`](https://github.com/halcyra/DYDownloader/commit/8ec1fecc093ebd5eb5df0bd9e380653eed4b5445)。

## 编译
进入 Actions → Build Android APK → Run workflow。成功后从 Artifacts 下载 APK，解压安装 app-debug.apk。源码及许可证随另一个构建产物提供。调试签名仅供个人测试。

## 使用
粘贴视频或账号分享链接，解析并选择作品后下载。按需在应用本地设置登录凭证。请勿把 Cookie、密码或个人数据提交至本仓库。仅下载本人或获得授权的作品。抖音接口可能变更，实际画质、水印及批量下载成功率需要真机验证。

当前尚未完成设备及在线功能测试。第一版保留上游原始界面和名称，以便先验证功能。
