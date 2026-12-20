# 何思成 Sicheng He

👋 我在**燕山大学**读**应用物理学**，用 **Julia** 和 **Python** 研究量子磁体，也动手做磁场成像仪器。[English](README.md)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/workbench.webp">
  <img align="right" src="assets/workbench.svg" width="44%" alt="我的物理实验台，示波器上扫过一段谱线，右边是扫描探头和边心蜂窝晶格">
</picture>

### <img src="assets/research.svg" width="21" align="top" alt=""> 研究兴趣

- **量子磁性**<br>
  用量子蒙特卡洛、DMRG 和精确对角化研究平带与自旋动力学。

- **量子纠错**<br>
  用配对模拟研究中性原子丢失和重装对表面码逻辑错误率的影响。

- **磁场成像**<br>
  编写 ESP32 采集程序和 Python 上位机，控制 TMR 探头做二维扫描。

### <img src="assets/open-source.svg" width="21" align="top" alt=""> 开源项目

[**五聚体自旋链**](https://github.com/Thatht137/heisenberg-pentamer-chain "Heisenberg 五聚体链，Julia 数值程序和数据") · [**原子重装模拟**](https://github.com/QuantumBFS/quantum.harness/pull/275 "中性原子表面码，QuantumBFS 第 275 号拉取请求") · [**Fighting Club**](https://github.com/Thatht137/ysu-client "燕山大学教务客户端，基于 Orahako 的 Android 分支")

<img src="assets/tools.svg" alt="Python、Julia、C++、Fortran、NumPy、Jupyter、Git、LaTeX" width="360">

### <img src="assets/preprints.svg" width="21" align="top" alt=""> 预印本

<p align="center">
  <a href="https://arxiv.org/abs/2610.21580" title="Flat-band ferrimagnetism in the edge-centered honeycomb antiferromagnet: From harmonic flat magnon to broad continuum"><img src="assets/flat-band-zh.svg" alt="何思成等，边心蜂窝反铁磁体中的平带亚铁磁性，arXiv 2610.21580" width="497"></a>
  <a href="https://arxiv.org/abs/2611.10636" title="Strong Collective Dynamics Hidden behind a Nearly Free Single-Particle Spectrum"><img src="assets/collective-zh.svg" alt="Zhixuan Zhao、Sicheng He 等，近自由单粒子谱背后的强集体动力学，arXiv 2611.10636" width="497"></a>
</p>

<details>
<summary>实验台上为什么有个六边形？</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/honeycomb-dark.svg">
    <img src="assets/honeycomb.svg" width="610" alt="边心格点的自旋波振幅正负交替">
  </picture>
</p>

它是[我第一篇预印本](https://arxiv.org/abs/2610.21580)里边心蜂窝晶格的一部分。在线性自旋波理论中，自旋波可以局域在六条边的中点。沿着六边形，振幅正负交替，相邻两个中点对同一顶点的贡献恰好相消。

我们在数值模拟中发现，量子涨落会把这个模式原本尖锐的谱峰展宽成连续谱。

</details>
