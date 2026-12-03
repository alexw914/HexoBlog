---
title: 首页
date: 2025-07-19 19:16:01
lang: zh-CN
header: false
comments: false
toc:
  enable: false
---

<div class="blog-home">
<header class="blog-home-intro">
  <h1>你好，我是 Alex</h1>
  <p>我用 C++ 和 Python 做模型部署与推理优化，主要关注端侧视觉和实时视频分析。我喜欢把模型接入完整的处理链路，再通过性能测试找出解码、前后处理和推理各自的瓶颈。</p>
  <nav class="blog-home-links" aria-label="首页导航">
    <a class="blog-home-button" href="/categories/">浏览技术笔记</a>
    <a href="#projects">查看开源项目</a>
    <a href="https://github.com/alexw914">GitHub</a>
  </nav>
</header>
<section aria-labelledby="engineering">
  <h2 id="engineering">工程实践</h2>
  <div class="blog-home-grid">
    <article>
      <h3>多路视频分析与异构推理</h3>
      <p>在 C++ 视频分析 SDK 中接入 TensorRT、RKNN 和 CANN 推理后端，通过复用推理实例与缓冲区，减少多路并发下的重复分配和延迟波动。</p>
    </article>
    <article>
      <h3>端侧量化与算子优化</h3>
      <p>在 RK3588 上部署检测、分类和关键点模型，评估量化对精度和推理耗时的影响，也用 NEON 和 OpenMP 优化过点云处理流程。</p>
    </article>
  </div>
</section>
<section aria-labelledby="projects">
  <h2 id="projects">开源项目</h2>
  <div class="blog-home-grid">
    <article>
      <h3><a href="https://github.com/alexw914/RK_VideoPipe">RK_VideoPipe</a></h3>
      <p>面向瑞芯微平台的 C++ 实时视频分析示例。基于 VideoPipe 将视频输入、YOLO 检测、目标跟踪、RTMPose 姿态估计和画面叠加串成可组合的流水线。</p>
    </article>
    <article>
      <h3><a href="https://github.com/alexw914/ASVspoof_CM">ASVspoof_CM</a></h3>
      <p>基于 PyTorch 和 SpeechBrain 的伪造语音检测实验，涵盖 ASVspoof 2021 的 LA 与 DF 任务，记录 ResNet 和 ECAPA-TDNN 的训练与评估。</p>
    </article>
    <article>
      <h3><a href="https://github.com/alexw914/SASVC">SASVC</a></h3>
      <p>将说话人验证与伪造语音检测结合，比较分数融合、嵌入融合和多任务学习三种方法。</p>
    </article>
    <article>
      <h3><a href="https://github.com/alexw914/ASVspoof2021-ECAPA-TDNN">ASVspoof2021-ECAPA-TDNN</a></h3>
      <p>针对 ASVspoof 2021 LA 任务的 ECAPA-TDNN 实验，提供 LFCC 特征提取、训练和 EER、min-tDCF 评估流程。</p>
    </article>
  </div>
</section>
<section aria-labelledby="notes">
  <h2 id="notes">技术笔记</h2>
  <ul>
    <li><a href="/2025/08/03/YOLOV8%E7%B3%BB%E5%88%97%E6%A8%A1%E5%9E%8B%E9%83%A8%E7%BD%B2%E4%B8%8E%E5%90%8E%E5%A4%84%E7%90%86/">YOLOv8 系列模型部署与后处理</a>。梳理检测、分割、姿态估计和旋转框模型的输出与后处理。</li>
    <li><a href="/2026/11/26/PTQ%E3%80%81QAT%E4%B8%8EQAD%E5%88%86%E6%9E%90%E5%AE%9E%E9%AA%8C/">PTQ、QAT 与 QAD 对比实验</a>。对比分类和检测任务中的量化结果。</li>
    <li><a href="/2026/11/26/vllm%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/">vLLM 执行引擎</a>。记录执行引擎的结构和推理流程。</li>
  </ul>
</section>
</div>
