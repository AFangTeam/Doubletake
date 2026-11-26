# Doubletake

两台相机拍同一个东西，并排比给别人看 —— 然后一键导出，直接进视频。

[English](README.md) · 简体中文

**仅支持照片 · macOS 26 或更新版本 · 使用 Xcode 从源码编译。** 应用界面为中文。[查看编译步骤](#编译)

| 应用中的对比视图 | 导出的 JPEG |
| --- | --- |
| [![Doubletake 分屏对比视图，两幅约塞米蒂瀑布照片均放大到 160%，底部显示缩放和保存控件。](examples/yosemite/workspace.jpg)](examples/yosemite/workspace.jpg) | [![导出的瀑布与骑手并排对比图。](examples/yosemite/comparison-preview.jpg)](examples/yosemite/comparison.jpg) |

两侧同步放大至 160%，再一起平移，让瀑布脚下的骑手留在画面里。左图用应用的 A/B 对比视图载入样片后渲染。点击右图可打开从该视图导出的 7680 × 3893 JPEG 原图。

### 用这两张样片试一次

1. [编译并启动应用](#编译)。新建文档，给 A 轨选择仓库里的 [left](examples/yosemite/left) 文件夹，给 B 轨选择 [right](examples/yosemite/right)。
2. 点 A 轨的照片，按住 ⌘ 再点 B 轨的照片。按**空格**打开双图对比。用 **+** 放大，拖动任意一侧可同步平移。
3. 在对比窗口按 **⌘S**，填写名称并选择保存位置。打开新文件夹里的 `comparison.jpg`，查看刚保存的视角。

样片取自卡尔顿·沃特金斯于 1871 至 1878 年间拍摄的《约塞米蒂瀑布》，分别裁自立体照片的左右两幅。扫描件没有相机 EXIF，应用显示两份 JPEG 的文件创建时间。美国国会图书馆将此件标为无已知出版限制。[原始照片与权利记录](https://www.loc.gov/pictures/item/2006676207/)

## 怎么用

**1 · 指向两个文件夹。** A 轨放一台相机的片，B 轨放另一台的。每张照片按 **EXIF 拍摄时间**落在共享的时间轴上 —— 两次拍摄是按时间先后对上的，不是按文件名排的。

**2 · 修掉时钟漂移。** 两台相机的时间永远对不齐：一台快三十秒，另一台的时区还是出厂设置。每条轨有自己的时间偏移，用 jog wheel 拖着调 —— 拖动微调，<kbd>Shift</kbd> 精细（慢 10 倍），<kbd>Option</kbd> 粗调（快 10 倍），每跨过一整秒有一次轻触觉反馈。对齐一次，文档就记住了。

**3 · 找到成对的那张。** 从任意一张，跳到另一条轨里拍摄时间最接近的那张 —— 通常就是你要的那张。

**4 · 对比。** 两张并排。放大之后**两边一起平移**；构图没对严的时候，按住 <kbd>⌘</kbd> 拖动就只动起手那一侧。EXIF 浮层只标出两张之间**真正不一样**的参数，不用自己肉眼扫两坨元数据。

**5 · 导出给剪辑用。** 一条命令写出一个命名文件夹，里面是：

| 文件 | 是什么 |
|---|---|
| `comparison.jpg` | 你当下看到的画面，带 zoom 和位移 |
| `original_comparison.jpg` | 两张未经调整、平摆左右 |
| 两张原图 | 原样保留 |
| `comparison-info.json` | 视图参数和 EXIF 摘要，之后想复刻这一帧可以读它 |

分屏 JPEG 的长边为 7680 像素，幕帘 JPEG 的长边为 4096 像素。另一边随对比区域的宽高比变化。

## 还有

- **时间轴空白段可折叠** —— 两场之间隔了三小时，不会把整个视图吃掉
- **保存对比** —— 给一组 A/B 命名存下来，之后一键跳回
- **红心收藏** —— 挑出留用的，整组导出
- **在 app 里把原片移到废纸篓** —— RAW+JPG 成对时当作一张，两个文件一起走

## 支持的格式

JPG/JPEG · HEIC/HEIF · PNG · TIFF · RAW（ARW、CR2、CR3、NEF、NRW、RAF、RW2、DNG、ORF、PEF、SRW、RWL、SRF）

同名的 RAW 和 JPG 算**一张照片**，不是两张。

## 当前状态

**只支持照片。** 扫描时遇到的视频文件会被跳过并计数 —— 视频支持是有意暂不做的。

作者在日常工作中使用 Doubletake 比较照片。目前通过源码编译运行，尚未提供签名安装包。

源码目录和 bundle identifier 仍然写着 `Timeline`，那是项目最早的名字。这是有意保留的：文档类型 `com.ericfang.timeline.compare` 已经写进了每一个存过的 `.timelinecompare` 文件里，改掉会让它们全部认不出来。

## 编译

需要 **macOS 26** 和带 macOS 26 SDK 的 Xcode。

```bash
git clone https://github.com/AFangTeam/Doubletake.git
cd Doubletake
open Timeline.xcodeproj
```

然后 ⌘R。需要在 target 的 Signing & Capabilities 里填你自己的签名团队。

## 文档格式

一个 `.timelinecompare` 文档是个包，装着 `compare.json`（轨道配置、时间偏移、收藏、保存的对比）和指向那两个文件夹的 security-scoped bookmark —— 重新打开时不用再挑一次文件夹就能拿回原片访问权。**照片本身从不会被拷进文档里。**

## 许可

[MIT](LICENSE)
