# Hardware

## Laptop

| Vendor        | Country/Region  | Famous Brand(s)                 |
|----------------------|--------------------------|---------------------------------------------|
| Lenovo 联想        | China              | ThinkPad , Legion (拯救者), IdeaPad (小新) |
| HP 惠普            | USA                |  OMEN (暗影精灵), EliteBook |
| Dell 戴尔          | USA                | Alienware (外星人)|
| Apple 苹果         | USA                | MacBook Air, MacBook Pro                   |
| Asus 华硕          | Taiwan| ROG (玩家国度)|
| Acer 宏碁          | Taiwan| Predator (掠夺者)|
| Microsoft 微软     | USA                | Surface                              |
| MSI 微星           | Taiwan| /|

## CPU

CPU厂商：intel、AMD

## 主板

## 散热器

## 内存

## 显卡

核显（集成显卡）特点：

- **集成在 CPU 内部**，与 CPU 共享系统内存（RAM），没有独立显存。
- **性能较弱**：适用于日常计算任务，如办公、网页浏览、高清视频播放。
- **功耗较低**：由于不需要额外的硬件，功耗较低，适合轻便笔记本等设备。
- **不支持高负载图形任务**：例如深度学习、3D 游戏等。

独显（独立显卡）特点：

- **独立显存**：拥有专用显存（VRAM），不占用系统内存。
- **性能强劲**：适用于高性能图形处理任务，如游戏、3D 渲染、深度学习。
- **功耗较高**：由于具备独立硬件和强大的计算能力，功耗较高，需更强的散热。
- **支持多个显示器**：可以连接多个显示器，支持更高的分辨率。


GPU厂商：intel、AMD和NVIDIA

AIC厂商-N卡：Asus、msi、colorful、影驰、zotac、INNO3D、耕升、铭瑄、yeston

显卡参数：显存容量、显存类型与代际、显存位宽、显存带宽、流处理器数量、核心频率、功耗。


## 电源

## 硬盘

## 机箱

## 显示器

原来的显示器：三星 27英寸 1080p

## 键鼠

AULA-F87pro

Logitech-M720


## Game Benchmarks

> 参考资料：[Explanation of different performance metrics -- CapFrameX](https://www.capframex.com/blog/post/Explanation%20of%20different%20performance%20metrics){:target=_blank}

FPS（平均帧率 / Frames Per Second）:每秒渲染的画面帧数（单位：`fps` 或 `Hz`），数值越高画面越流畅。

FT（平均帧时间 / Frametime）：相邻两帧画面之间的时间间隔（单位：`ms`），即 *The time intervals between the individual images*。与平均帧率互为倒数，即 $\text{FPS} = \frac{1000}{\text{FT (ms)}}$

1%（1% Low / P1 帧率）：把录制期间每一帧的耗时（FT）换算成等效帧率后，从低到高排序，取第 $1\%$ 分位点对应的帧率（或最慢 $1\%$ 帧的平均帧耗时换算帧率）。

!!! info 

    假设最慢的2 帧，一帧花了100 ms（换算 10 fps），另一帧卡死了花了 500 ms（换算 2 fps）：
    
    平均耗时是 $(100 + 500) / 2 = 300\text{ ms}$，换算回来是 $1000 / 300 \approx 3.33\text{ fps}$。

    故 $1\%: 3.33\text{fps}$

GPU Clock（GPU 运行频率）：显卡核心的实时工作时钟频率（单位：MHz），反映显卡的算力输出挡位；满载游戏时应稳在标称加速频率附近，若伴随高温大幅下跌则说明触发了过热或功耗降频。

CPU Clock（CPU 运行频率）：处理器核心的实时工作时钟频率（单位：MHz），直接决定单核指令处理速度；游戏通常只吃满少数核心，因此总占用率低但频率跑满属于正常现象。



