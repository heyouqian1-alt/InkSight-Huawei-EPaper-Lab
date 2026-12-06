# InkSight V0.5.3 — 8 FPS 级四色电子纸黑白动态显示里程碑

**BINGAIGROUP · 2026-12-07 (UTC+8)**

## Overview / 研究概述

InkSight reports a mean update completion rate of **8.142 FPS** for a Snake demo on a 768 × 552 canvas using dirty-region updates, with clean white backgrounds and no obvious ghosting observed during a 100-frame bench test. An exploratory configuration reached **14.239 FPS**, with visible quality compromises. This is monochrome dynamic updating on a native four-pigment panel, not four-color video or repeated full-panel refreshes.

本次研发基于 ESP32-C3 与华为 nova 系列拆机 3.98 英寸四色电子纸（JD79665AA，768 × 552 可见像素）。项目解决了本轮游戏测试中的明显黄色背景、黑色残影及规律性竖纹，实现 8 FPS 级高质量黑白动态显示。

## Bench results / 实测记录

| Scenario | Canvas / window | Mean completion rate | Visual observations |
| --- | --- | --- | --- |
| Snake | 768 × 552, dirty-region updates | **8.142 FPS** | 100-frame test; no obvious yellow background, black ghosting or grid artifacts observed |
| Tetris | 400 × 440, dirty-region updates | **8.130 FPS** | Clean background and sharp block contours |
| High-speed exploratory mode | Dynamic dirty-region updates | 11.17–11.21 FPS | Visible pale yellow background |
| Peak experimental mode | Dynamic dirty-region updates | **14.239 FPS** | Faint grid artifacts and reduced contrast |
| Web scrolling | 768 × 552 | 4.22–4.91 FPS | Fine text still lacks contrast |
| Large-text e-book | 768 × 552 | Approx. 0.41 s/page | Clear text; slight ghosting after page five |

游戏测试平均完成率包含高压安全换气开销。8 FPS 档采用差分更新；768 × 552 是游戏画布大小，而非每帧写入的像素面积。14 FPS 为速度探索结果，不能等同于高画质或长时间稳定运行。电子书约 0.41 秒为报告中的单页处理耗时，实际测试翻页节拍为 2 秒。

## Hardware demo / 真实硬件高刷演示

[观看实屏视频（MP4，47.7 秒，540p，30 FPS）](../media/inksight-v053-web-demo.mp4) · [直接下载](https://raw.githubusercontent.com/heyouqian1-alt/InkSight-Huawei-EPaper-Lab/main/media/inksight-v053-web-demo.mp4)

视频为实际台架演示的网页压缩版，保持原播放速度；视频编码帧率不等同于面板实际光学刷新率。

## Engineering contributions / 技术进展

- 针对当前面板批次优化黑白转换的驱动时序，降低擦白发黄与黑残影。
- 通过控制器配置、窗口机制与合规 SPI 通信验证，消除本轮观察到的规律性竖纹。
- 结合差分更新、像素历史状态跟踪与安全供电调度，减少不必要的刷新开销。
- 保留原厂恢复及面板安全保护，不修改 OTP/MTP。

## Evidence and limitations / 证据边界

结果来自项目研发报告中的真实台架遥测及操作者光学目检，已附实屏演示压缩视频，但尚未提供逐帧光学测量和长期可靠性数据。未验证全部面板批次。不宣称全球首创、世界纪录、四色同时高刷或 8 FPS 全像素刷新；欢迎社区提供同类公开实测结果进行比较。

Next steps: continuous e-book page turns, static native-color regions combined with fast monochrome content, improved thin-text contrast, cross-panel replication, and endurance testing.

## Acknowledgements / 上游研究

- [panyihang/3.98Inch-ESP32C3-EPD](https://github.com/panyihang/3.98Inch-ESP32C3-EPD)
- [Natsuki-Min/jd79665aa-driver](https://github.com/Natsuki-Min/jd79665aa-driver)
- [E-paper LUT research by Jonas Niesner](https://github.com/jonasniesner/epaper-lut-research)

[Website article / 网站专题](https://bingaigroup.com/blog/inksight-huawei-epaper-fast-refresh-milestone/)

本页仅发布研发成果摘要。核心驱动源码、固件、波形配方、内部驱动参数与原始内部报告不随本次发布公开。
