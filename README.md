# 连景 FrameFlow

> 把一张横图，切成 N 张严格 3:4 的竖图。

**🌐 在线使用：[guozhee.github.io/frameflow](https://guozhee.github.io/frameflow/)** —— 打开就能用，不用下载。

小红书和微信贴图号的最大展示区域是 3:4 竖图，但很多横图的构图更好。这个工具把横图切成多张 3:4 竖图，读者左右滑动时，视觉上近似还原原本的横图构图。

**纯前端，单文件，零上传**——图片全程留在本地，双击 `index.html` 就能用。

---

## 核心约束

N 张 3:4 横排，每张宽高必须完全一致（否则平台会错位），所以总裁切区域的比例必然锁死为 **3N : 4**，接缝必然均分。可调的只有裁切框的位置和大小。

由此推出一个重要事实：**相机 3:2 横图切 2 张是零裁剪**（3:2 恰好等于 3N:4），是唯一的无损档位。

| 档位 | 相机 3:2 图的画面保留率 |
|---|---|
| 2 张 | 100%（零裁剪） |
| 3 张 | 66.7% |
| 4 张 | 50% |
| 5 张 | 40% |
| 6 张 | 33.3% |

图越宽，需要的张数越多。按 `min(a,b)/max(a,b)` 计算，各比例的最优档位：

| 原图比例 | 最优张数 | 保留率 |
|---|---|---|
| 3:2 | 2 张 | 100% |
| 16:9 | 2 张 | 84.4% |
| 2:1 | 3 张 | 88.9% |
| 4:1 | 5 张 | 93.8% |

4:1 切 6 张反而降到 88.9%——因为目标比例 4.5 已经超过原图，开始裁掉上下。

---

## 功能

**输入**
- 点击 / 拖拽 / ⌘V 粘贴，支持 JPG / PNG
- 自动读取 EXIF 方向并在解码时转正

**裁切**
- 2 / 3 / 4 / 5 / 6 张，悬停可见画面保留率
- 拖四角等比缩放（对角为锚点）
- 拖画面平移，滚轮 / 双指缩放，双击复位

**输出**
- 尺寸档位：原始 / 3000×4000 / 2400×3200 / 1800×2400 / 1200×1600 / 900×1200
- 所有档位都是严格 3:4 的整数尺寸，避免平台重编码时产生亚像素错位
- 裁切不足时插值放大并明确提示
- 导出前显示预估体积

**色彩**
- 解析 ICC 识别色域（sRGB / Display P3 / Adobe RGB / ProPhoto RGB / Rec.2020 / Apple RGB / Generic RGB）
- **JPG** 的 ICC 在 APP2 段，直接读取；**PNG** 的在 `iCCP` chunk 且经 zlib 压缩，用浏览器原生 `DecompressionStream` 解压（无第三方依赖）
- 无 ICC 时退回读 EXIF `ColorSpace` 标签（仅 JPG）
- 统一转换到 sRGB，并手工注入标准 sRGB ICC
- 广色域或 HDR 素材会明确告知处理后果

**元数据**
- **JPG** 完整保留拍摄参数（相机、镜头、ISO、快门、光圈）；PNG 一般不带 EXIF，此项为空
- PNG 带透明通道时，导出自动填白底（JPEG 不支持透明）
- 方向字段强制改为 1（像素已旋转，不改会二次旋转）
- 断开 IFD1，移除原图内嵌缩略图（否则文件管理器显示裁切前的画面）

```
源图      Orientation = Rotate 90 CW
输出      Orientation = Horizontal (normal)   ✓
```

---

## 使用

```bash
# 下载后直接双击
open index.html
```

修改代码请改 `frameflow.template.html`（含 ICC 占位符），然后构建：

```bash
python3 -c "
import base64, pathlib
tpl = pathlib.Path('frameflow.template.html').read_text(encoding='utf-8')
icc = pathlib.Path('/System/Library/ColorSync/Profiles/sRGB Profile.icc').read_bytes()
pathlib.Path('index.html').write_text(
    tpl.replace('__SRGB_ICC_B64__', base64.b64encode(icc).decode()), encoding='utf-8')
"
```

手机测试（同一 WiFi，**需在项目目录下执行**，否则服务的是别的目录）：

```bash
cd /path/to/frameflow
python3 -m http.server 8765 --bind $(ipconfig getifaddr en0)
```

---

## 技术说明

单文件 57KB，无外部依赖：

```
index.html
├── 内联 CSS
├── 内联 sRGB ICC（base64）
└── 内联 JS
    ├── 图片解析    JPEG 段遍历 / PNG chunk 遍历
    │               ICC 提取（APP2 / iCCP+zlib）/ EXIF 方向 / HDR 检测
    ├── 裁切模型    纯函数，无 DOM 依赖（为移植预留）
    ├── 渲染        Canvas 2D，dpr 适配
    ├── 交互        Pointer Events 统一鼠标与触摸
    └── 导出        离屏裁切 → 注入 EXIF + ICC → 手写 ZIP（store + CRC32）
```

`diag.html` 是一个独立的元数据诊断页，用来排查"手机上传后丢 ICC / 丢 EXIF"这类问题——它目前只解析 JPEG，会列出文件实际的段结构、ICC 大小、EXIF ColorSpace 值。

---

## 已知限制

1. **不支持 HEIC**。需先导出为 JPG；原因见下。
2. **HDR 压平为 SDR**。检测到会明确告知格式，但不保留增益图。
3. **平台亚像素缝无法根除**。两张图在平台上作为独立元素渲染，显示宽度非整数时中间会露出约 0.5px 背景。真机高倍屏下基本不可见。
4. **EXIF 尺寸字段未更新**。主流软件按实际解码尺寸处理，影响很小。
5. **超大图受限**。iOS Safari 的 canvas 面积上限是 16,777,216 px²（4096×4096），超过后 canvas 静默失效——不报错，只是导出一张空白图。
   选「原始大小」导出时需留意：单张 3375×4500 约 15.2MP 安全，4500×6000 的 27MP 就会失败。

### 为什么不支持 HEIC

不是格式问题，是浏览器侧没有解码通路：

- `libheif-js` 只解码主图，API 里没有辅助图入口，拿不到 HEIC 的增益图
- `purejsimage` 只认 JPEG / AVIF
- sips 转 JPEG 只写 Apple 私有 `HDRGainCurve`，不是通用 Ultra HDR；ffmpeg 转则完全丢失

实测 iPhone 15 Pro 的 HEIC：主图 6×8 tile grid，增益图是独立的 item，真实 HDR 内容（25.7% 像素超出 SDR 白点，2.25 档余量）。格式本身没问题，是通路上缺环。

---

## 验证

**色彩管理**（用 PIL 的 ImageCms 生成参考比对）

| 对比对象 | MAE |
|---|---|
| 浏览器输出 vs 正确转换 | 1.90 |
| 浏览器输出 vs 未转换 | 3.55 |
| 有符号均值差 R/G/B | −0.03 / +0.05 / +0.02 |

**无缝性**（4500×3000 切 2 张，原始尺寸）

```
第一张最后一列 → 源图对应列：MAE 0.05
第二张第一列   → 源图对应列：MAE 0.08
无损横向拼接后，接缝附近偏差 ±0.02
```

详见 [`项目进度.md`](./项目进度.md)。
