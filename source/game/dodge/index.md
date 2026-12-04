---
title: 60-Second Dodge & Collect
header: false
lang: en
comments: false
toc:
  enable: false
---

<div class="dodge-game" lang="en">
  <div class="game-toolbar">
    <nav class="game-switch-links" aria-label="Game selection">
      <a href="/game/">Memory</a>
      <a href="/game/dodge/" aria-current="page">Dodge</a>
    </nav>
    <button type="button" class="game-sound" aria-label="Sound" aria-pressed="true"><i class="fa-solid fa-volume-high" aria-hidden="true"></i></button>
  </div>
  <div class="dodge-hud" hidden>
    <span>Time <strong id="dodge-time">60</strong>s</span>
    <span>Score <strong id="dodge-score">0</strong></span>
    <span>Lives <strong id="dodge-lives" role="img" aria-label="3 lives remaining"><i class="fa-solid fa-heart" aria-hidden="true"></i><i class="fa-solid fa-heart" aria-hidden="true"></i><i class="fa-solid fa-heart" aria-hidden="true"></i></strong></span>
  </div>
  <div class="dodge-stage">
    <canvas id="dodge-field" width="640" height="420" tabindex="0" aria-label="Dodge and Collect playfield. Use the arrow keys or WASD, or press and hold to move."></canvas>
    <div class="dodge-overlay" id="dodge-ready">
      <h1>60-Second Dodge &amp; Collect</h1>
      <p>Use the arrow keys or WASD, or press and hold on the playfield to move. Collect cyan shards before their rings run out (+10 points). Hitting a purple obstacle costs one life.</p>
      <button type="button" id="dodge-start">Start Game</button>
    </div>
    <div class="dodge-overlay" id="dodge-result" hidden>
      <h2>Game Over</h2>
      <p id="dodge-summary" role="status"></p>
      <button type="button" id="dodge-restart">Play Again</button>
    </div>
  </div>
  <audio data-sound="collect" src="/game/dodge/sounds/collect.wav" preload="auto"></audio>
  <audio data-sound="hit" src="/game/dodge/sounds/hit.wav" preload="auto"></audio>
  <audio data-sound="finish" src="/game/dodge/sounds/finish.wav" preload="auto"></audio>
</div>
<script type="module" src="/game/dodge/dodge.js"></script>
