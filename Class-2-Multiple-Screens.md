> Author: [George Liao](https://github.com/GeorgeLiao1203)

# Multiple Screen

### Density-independent pixel (dp)

px = dp * (dpi / 160)

For example, on a 240 dpi screen, 1 dp equals 1.5 physical pixels.

### A set of generalized densities

ldpi (low) ~120dpi

mdpi (medium) ~160dpi

tvdpi ~213dpi

hdpi (high) ~240dpi

xhdpi (extra-high) ~320dpi

xxhdpi (extra-extra-high) ~480dpi

xxxhdpi (extra-extra-extra-high) ~640dpi

### Devices

|Devices| Chosen screen density (dpi)|Resolution (Display px)| Resolution (dp)|Screen Size|Smallest Width  (dp)|Resource(Density)|
| --- | --- | --- | --- | --- | --- | --- |
| A86 | 480 | 1920x1080 | 640x360 | 5" | sw360 |xxhdpi |
| A500CG | 320 | 1280x720 | 640x360 | 5" | sw360 | xhdpi |
| TF103C | 160 | 1280x800 | 1280x800 | 10" | sw800 | mdpi |

### res (resource)

res/layout-$(DPI)/my_layout.xml        // layout

res/drawable-$(DPI)/graphic.png         // bitmap

res/mipmap-$(DPI)/my_icon.png         // launcher icon

### 實作

請各位從 Android Studio 上藉由 AVD 開啟各 DPI 的畫面(方便下一篇開始實作)
