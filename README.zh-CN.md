<a href="https://arxiv.org/abs/2610.21580">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/honeycomb-dark.svg">
    <img src="assets/honeycomb.svg" width="100%" alt="何思成 · Sicheng He 及我研究的边心蜂窝晶格">
  </picture>
</a>

**燕山大学应用物理学本科生** · [English](README.md)

我用数值模拟研究量子磁体中自旋的集体运动。在实验室，我给一台磁场扫描仪写了 ESP32 固件和 Python 上位机，把探头逐点采集的读数画成二维磁场图。

<details>
<summary>图中的正负号是什么意思？</summary>

六个边心格点上的自旋波振幅正负交替。相邻两个格点对公共顶点的贡献正好相消，所以在线性自旋波理论中，这个模式只分布在这六个格点上。

</details>

### 预印本

[**边心蜂窝反铁磁体中的平带亚铁磁性**](https://arxiv.org/abs/2610.21580 "Flat-band ferrimagnetism in the edge-centered honeycomb antiferromagnet: From harmonic flat magnon to broad continuum")  
**Sicheng He** 等 · arXiv:2610.21580  
量子涨落使原本尖锐的平带磁振子峰展宽为连续谱，谱重心却几乎不随动量变化。

[**近自由单粒子谱背后的强集体动力学**](https://arxiv.org/abs/2611.10636 "Strong Collective Dynamics Hidden behind a Nearly Free Single-Particle Spectrum")  
Zhixuan Zhao、**Sicheng He** 等 · arXiv:2611.10636  
同一个轨道上，单粒子谱看起来几乎和自由粒子一样，自旋却能表现出强烈的集体运动。

### 代码

- [**Heisenberg 五聚体链**](https://github.com/Thatht137/heisenberg-pentamer-chain) · 用 Julia 做精确对角化和 DMRG 计算，研究五聚体链的自旋能隙与关联函数。
- [**中性原子表面码**](https://github.com/QuantumBFS/quantum.harness/pull/275) · 原子丢失后，什么时候重装更好？我用配对模拟比较了不同重装时机下的逻辑错误率。
- [**Fighting Club**](https://github.com/Thatht137/ysu-client) · 我基于 Orahako 维护的燕大 Android 客户端，用来查课表、找空教室。
