---
title: Home
date: 2025-07-19 19:16:01
lang: en
header: false
comments: false
toc:
  enable: false
---

<div class="blog-home" lang="en">
<header class="blog-home-intro">
  <h1>Hi, I’m Alex</h1>
  <p>I’m an algorithm engineer based in Shanghai, China. I bring computer vision models and large language models (LLMs) into production, with a focus on inference runtimes, quantization, and kernel optimization.</p>
  <nav class="blog-home-links" aria-label="Homepage navigation">
    <a class="blog-home-button" href="/categories/">Browse technical notes</a>
    <a href="#projects">Explore open source</a>
    <a href="https://github.com/alexw914">GitHub</a>
  </nav>
</header>
<section aria-labelledby="engineering">
  <h2 id="engineering">Engineering</h2>
  <div class="blog-home-grid">
    <article>
      <h3>Inference runtimes and deployment</h3>
      <p>I use C++ and Python with PyTorch and ONNX, and work with TensorRT, RKNN, and CANN for vision deployment. For LLM serving, I explore how vLLM schedules and executes inference.</p>
    </article>
    <article>
      <h3>Quantization and kernel optimization</h3>
      <p>I use PTQ and QAT to balance model accuracy and inference latency, and use CUDA, ARM NEON, and OpenMP to optimize kernels and processing pipelines.</p>
    </article>
  </div>
</section>
<section aria-labelledby="projects">
  <h2 id="projects">Open-source projects</h2>
  <div class="blog-home-grid">
    <article>
      <h3><a href="https://github.com/alexw914/RK_VideoPipe">RK_VideoPipe</a></h3>
      <p>A C++ real-time video pipeline for Rockchip devices, with YOLO detection, object tracking, and RTMPose pose estimation.</p>
    </article>
    <article>
      <h3><a href="https://github.com/alexw914/ASVspoof_CM">ASVspoof_CM</a></h3>
      <p>Speech spoofing detection experiments for ASVspoof 2021 LA and DF using PyTorch and SpeechBrain.</p>
    </article>
    <article>
      <h3><a href="https://github.com/alexw914/SASVC">SASVC</a></h3>
      <p>Spoofing-aware speaker verification using score fusion, embedding fusion, and multitask learning.</p>
    </article>
    <article>
      <h3><a href="https://github.com/alexw914/ASVspoof2021-ECAPA-TDNN">ASVspoof2021-ECAPA-TDNN</a></h3>
      <p>An ECAPA-TDNN baseline for ASVspoof 2021 LA with LFCC feature extraction, training, and evaluation.</p>
    </article>
  </div>
</section>
<section aria-labelledby="github-stats">
  <h2 id="github-stats">GitHub activity</h2>
  <div class="blog-home-links blog-home-stats">
    <a href="https://github.com/alexw914">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=alexw914&amp;theme=github" alt="Alex’s GitHub activity statistics" width="340" height="180" loading="lazy">
    </a>
    <a href="https://github.com/alexw914?tab=repositories">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=alexw914&amp;theme=github" alt="Alex’s GitHub repositories by primary language" width="340" height="180" loading="lazy">
    </a>
  </div>
</section>
<section aria-labelledby="notes">
  <h2 id="notes">Technical notes</h2>
  <ul>
    <li><a href="/2025/08/03/YOLOV8%E7%B3%BB%E5%88%97%E6%A8%A1%E5%9E%8B%E9%83%A8%E7%BD%B2%E4%B8%8E%E5%90%8E%E5%A4%84%E7%90%86/">YOLOv8 deployment and post-processing</a> for detection, segmentation, pose estimation, and rotated boxes.</li>
    <li><a href="/2026/11/26/PTQ%E3%80%81QAT%E4%B8%8EQAD%E5%88%86%E6%9E%90%E5%AE%9E%E9%AA%8C/">PTQ, QAT, and QAD experiments</a> on classification and detection.</li>
    <li><a href="/2026/11/26/vllm%E6%89%A7%E8%A1%8C%E5%BC%95%E6%93%8E/">Inside the vLLM execution engine</a> and its inference workflow.</li>
  </ul>
</section>
</div>
