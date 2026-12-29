# Midnight Velocity · 午夜疾驰

**[▶ Play in your browser · 在线试玩](https://jeffu0314.github.io/midnight-velocity/)**

Race five AI drivers or take a solo practice run across eight original tracks. Switch between **Grip**, **Sport** and **Drift** to find your line through a downhill hairpin, an icy lakeside bend or a tropical downpour.

支持键盘、手柄和手机触控。想先熟悉车感，可以选 **晴海环线 · 抓地**。想试试一路漂下山，选 **秋名山 · 漂移**，在发夹弯前短点手刹，车尾滑出后逐渐补油。

## V10 · Monsoon Jungle 南洋暴雨

Select **南洋暴雨 → 训练模式 → 开始训练**. Use **C** if you need to switch to the cockpit, then press **J** to jump to the waterfall. Press **J** again for the aquaplaning drill. Try the same puddle twice, braking earlier on the second run.

1. **穿过瀑布**　在训练模式下使用驾驶舱视角，按一次 `J` 直达瀑布前。直行穿过水幕，等雨刷扫开视野。
2. **高速水滑**　再按一次 `J`。第一趟带速入水，按 `K` 重试，第二趟提前减速。比较两次打方向时车头的反应。
3. **横流涉水**　再按一次 `J`。水流会把车推向右侧，入水前在右边留出修正空间。

## Controls · 操作

| Action · 动作 | Keyboard · 键盘 | Gamepad · 手柄 |
| --- | --- | --- |
| Steer · 转向 | A / D | 左摇杆 |
| Throttle / Brake · 油门 / 刹车 | W / S | RT / LT |
| Handbrake · 手刹 | Space | A |
| Nitro · 氮气 | Shift | X |
| Camera / Look back · 切视角 / 按住回望 | C / V | Y / RB |
| Wipers · 雨刷 | B | R3 |
| Recover · 车辆回正 | R | B |
| Next drill / Retry · 下一项 / 重试 | J / K | 十字键右 / 左 |
| Next song · 切歌 | G | LB |
| Pause · 暂停 | Esc | Start |

**Touch · 触屏**　横屏握持，左手左右滑动转向，右手按住油门向下滑可收油。点相机切换视角，长按回望。驾驶舱里点雨刷图标可切换自动、慢速、快速和关闭。

## Tracks · 赛道

| Track · 赛道 | Distance · 赛程 | Highlights · 路况 |
| --- | ---: | --- |
| Harumi Bay · 晴海环线 | 2 × 2.930 km | 海岸长弯，适合练习制动点 |
| Shinjuku Loop · 新宿夜环 | 2 × 3.343 km | 雨夜高架，湿滑路面 |
| Akina Downhill · 秋名山 | 7.132 km | 连续下坡发夹弯 |
| Shirakawa · 白川林道 | 4.841 km | 砂石、泥潭和积水 |
| Snow Ridge · 雪见山 | 5.695 km | 雪山下坡，发夹弯与薄冰 |
| Aurora Lake · 极光湖 | 2 × 2.563 km | 夜间环湖，冰面长弧 |
| Redrock Canyon · 赤岩峡谷 | 8.982 km | 石拱、松沙和飞坡 |
| Monsoon Jungle · 南洋暴雨 | 6.795 km | 雷暴、瀑布和河道横流 |

比赛为玩家与五名 AI 同场竞速。自由训练不限时，单程赛道抵达终点后自动回到起点。分段练习不会覆盖完整赛道的计时纪录。

## Running locally · 本地运行

Download the raw [`index.html`](./index.html) file and open it in a WebGL 2 browser. The game and its assets are bundled in that one file. No build step is required.

设置和成绩保存在当前浏览器中。在线版与本地文件的存档各自独立。画面卡顿时可在设置中选择性能档，桌面端按 `F7` 查看帧率。

## Credits · 致谢

- [Three.js r170](https://github.com/mrdoob/three.js/tree/r170) · MIT license included in the game.
- [Poly Haven](https://polyhaven.com/license) · CC0 assets · [Gravelly Sand](https://polyhaven.com/a/gravelly_sand) by Dario Barresi, [Aerial Grass Rock](https://polyhaven.com/a/aerial_grass_rock) and [Asphalt 02](https://polyhaven.com/a/asphalt_02) by Rob Tuytel, [Kloofendal 48d](https://polyhaven.com/a/kloofendal_48d_partly_cloudy) by Greg Zaal.
