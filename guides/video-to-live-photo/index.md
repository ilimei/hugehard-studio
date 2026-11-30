# iPhone 视频转 Live Photo（实况照片）怎么做

> 使用《这图能改》在 iPhone 上打开“工作台”，选择“照片或视频”并导入视频。进入编辑器后，在底部模式栏选择“实况”，再截取最多 3 秒、设置封面、画质和声音，并保存到照片图库。视频转换在设备本机完成。App 支持 iOS 17 及以上，iPad 可使用 iPhone 兼容模式。公开 TestFlight 版 v1.2 (11) 当前可加入安装，App Store 版尚未上架。

[加入 TestFlight 公开测试 v1.2 (11)](https://testflight.apple.com/join/GK8ht2vv)

## 操作要点

1. 在“工作台”选择“照片或视频”并导入视频；进入编辑器后，在底部模式栏选择“实况”。
2. 在时间轴选择片段，最长 3 秒。预览播放原片段；点击生成后才开始编码。
3. 在片段内选择封面帧。预览和导出使用同一帧。
4. 选择“原尺寸”“高清”或“小体积”，并决定是否保留原片声音。三个画质档位分别把输出长边限制为 4096、1920 和 1280 px；较小画面不会被放大。长边超过 4096 px 的源视频不受支持。
5. 生成后预览配对的照片与视频资源，再保存到照片图库。转换在设备本机进行，不会把源视频上传到 App 开发者服务器。

## 兼容与显示限制

- 视频能否导入与转换取决于 iOS 能否读取文件及其编码。MP4 是容器格式，不能据此保证其中每种视频编码都受支持；App 不承诺支持所有视频格式。
- 某些 HDR 视频的亮部和颜色可能与原片不同；当前版本不保证保留 HDR 显示效果。
- 保存后可到 iOS「设置」→「墙纸」试用，唤醒时是否播放由 iOS 判定。为锁屏制作素材时，可用 1.2 (11) 的[「动态墙纸」导出模式](https://hugehard.app/guides/video-to-live-photo-wallpaper/)生成竖屏实况照片。

## 演示录屏

[播放历史功能演示录屏](https://hugehard.app/assets/video-to-live-photo-demo.mp4)。历史模拟器录屏使用简体中文界面，画面可能与 v1.2 (11) 不同。录屏剪去了等待片段，剪辑后时长为 19 秒，不代表转换用时。

## 相关页面

- [产品介绍](https://hugehard.app/apps/this-pic-can-change/)
- [使用支持](https://hugehard.app/apps/this-pic-can-change/support.html)
- [HTML 指南](https://hugehard.app/guides/video-to-live-photo/)
