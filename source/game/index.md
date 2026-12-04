---
title: Memory Game
header: false
lang: en
comments: false
toc:
  enable: false
---

<div class="memory-game" lang="en">
  <div class="game-toolbar">
    <nav class="game-switch-links" aria-label="Game selection">
      <a href="/game/" aria-current="page">Memory</a>
      <a href="/game/dodge/">Dodge</a>
    </nav>
    <button type="button" class="game-sound" aria-label="Sound" aria-pressed="true"><i class="fa-solid fa-volume-high" aria-hidden="true"></i></button>
  </div>
  <div class="memory-controls">
    <fieldset id="memory-difficulty" aria-label="Difficulty">
      <div class="memory-levels">
        <label><input type="radio" name="memory-level" value="6"><span>Easy</span></label>
        <label><input type="radio" name="memory-level" value="8" checked><span>Normal</span></label>
        <label><input type="radio" name="memory-level" value="12"><span>Hard</span></label>
      </div>
    </fieldset>
    <button type="button" id="memory-restart">Restart</button>
  </div>
  <p id="memory-status" role="status"></p>
  <div id="memory-board" role="group" aria-label="Memory cards"></div>
  <audio data-sound="flip" src="/game/sounds/flip.wav" preload="auto"></audio>
  <audio data-sound="match" src="/game/sounds/match.wav" preload="auto"></audio>
  <audio data-sound="mismatch" src="/game/sounds/mismatch.wav" preload="auto"></audio>
</div>
<script type="module" src="/game/memory.js"></script>
