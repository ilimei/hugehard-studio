# How to turn an iPhone video into a Live Photo

> On iPhone, open Studio (“工作台”) in This Pic Can Change, choose Photo or video (“选择照片或视频”), and import a video. In the editor’s bottom mode bar, select Live Photo (“实况”), select up to three seconds, set a cover, quality, and sound, then save the paired result to Photos. Conversion runs on device. The app supports iOS 17 and later, and runs on iPad in iPhone compatibility mode. Public TestFlight build 1.2 (11) is available to install. The App Store version is not yet available.

[Join the public TestFlight beta · 1.2 (11)](https://testflight.apple.com/join/GK8ht2vv)

## Steps

1. In Studio (“工作台”), choose Photo or video (“选择照片或视频”) and import a video. In the editor’s bottom mode bar, select Live Photo (“实况”).
2. Select a segment on the timeline, up to three seconds. Preview plays the source segment; encoding begins after you choose Generate.
3. Choose a cover frame from inside the selected segment. Preview and export use the same frame.
4. Choose Original (“原尺寸”), HD (“高清”), or Compact (“小体积”) quality, then decide whether to keep source audio. The three settings cap the output long edge at 4,096, 1,920, and 1,280 pixels respectively; smaller footage is not enlarged. Source video with a long edge above 4,096 pixels is unsupported.
5. Generate and preview the paired photo and video assets, then save them to Photos. Conversion runs on device and does not upload the source video to the app developer’s servers.

## Compatibility and display limits

- Import and conversion depend on whether iOS can read the file and its encoding. MP4 is a container format; it does not guarantee that every video encoding inside it is supported. The app does not claim to support every video format.
- Highlights and colors in some HDR footage may look different from the source. The current version does not guarantee preservation of HDR appearance.
- After saving, try it in iOS Settings > Wallpaper. iOS determines whether it plays on wake. Build 1.2 (11) has a [Lock Screen (“动态墙纸”) output](https://hugehard.app/en/guides/video-to-live-photo-wallpaper/) for preparing a portrait Live Photo.

## Video demonstration

[Watch the historical feature-demo recording](https://hugehard.app/assets/video-to-live-photo-demo.mp4). This Simulator recording shows the Simplified Chinese interface and may differ from build 1.2 (11). The 19-second edit skips time spent waiting for conversion.

## Related pages

- [Product overview](https://hugehard.app/en/apps/this-pic-can-change/)
- [Product support](https://hugehard.app/en/apps/this-pic-can-change/support.html)
- [HTML guide](https://hugehard.app/en/guides/video-to-live-photo/)
