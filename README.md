<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trumpify — Color-Preserving Pixel Rearranger</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #f97316;
      --accent-hover: #ea580c;
      --border: #334155;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      padding: 24px 16px;
      background: var(--bg);
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
    }
    h1 { margin: 0 0 6px; font-size: 2rem; letter-spacing: -0.02em; }
    p.sub { margin: 0 0 24px; color: var(--muted); text-align: center; max-width: 560px; }
    .container {
      width: 100%;
      max-width: 900px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-bottom: 18px;
    }
    label.field {
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 0.9rem;
      color: var(--muted);
    }
    input[type="file"], select, input[type="range"] {
      background: #0f172a;
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px;
      font-size: 0.9rem;
    }
    input[type="range"] { padding: 4px 0; cursor: pointer; }
    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      margin-bottom: 18px;
    }
    button {
      background: var(--accent);
      color: white;
      border: none;
      border-radius: 8px;
      padding: 10px 18px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s;
    }
    button:hover:not(:disabled) { background: var(--accent-hover); }
    button.secondary { background: #334155; }
    button.secondary:hover:not(:disabled) { background: #475569; }
    button:disabled { opacity: 0.5; cursor: not-allowed; }
    .status { font-size: 0.88rem; color: var(--muted); margin-left: auto; }
    .stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      background: #020617;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
    }
    canvas#outputCanvas {
      width: 100%;
      max-width: 512px;
      aspect-ratio: 1 / 1;
      image-rendering: pixelated;
      border-radius: 6px;
      background: #000;
    }
    .scrubber {
      width: 100%;
      max-width: 512px;
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.85rem;
      color: var(--muted);
    }
    .scrubber input { flex: 1; }
  </style>
</head>
<body>
  <h1>Trumpify</h1>
  <p class="sub">
    Rearranges the exact pixels of any source image to form your target image—runs 100% locally in Chrome & Safari with no server.
  </p>

  <div class="container">
    <div class="grid">
      <label class="field">
        1. Source Image (pixels to move)
        <input type="file" id="sourceInput" accept="image/*" />
      </label>
      <label class="field">
        2. Target Image (e.g., trump.jpg)
        <input type="file" id="targetInput" accept="image/*" />
      </label>
      <label class="field">
        Grid Resolution
        <select id="gridSize">
          <option value="32">32 × 32 (Instant)</option>
          <option value="48">48 × 48 (Fast)</option>
          <option value="64" selected>64 × 64 (Balanced)</option>
          <option value="96">96 × 96 (Detailed)</option>
        </select>
      </label>
      <label class="field">
        Proximity Importance: <span id="proxVal">0.15</span>
        <input type="range" id="proxSlider" min="0" max="1" step="0.01" value="0.15" />
      </label>
    </div>

    <div class="actions">
      <button id="runBtn">Generate Morph</button>
      <button id="playBtn" class="secondary" disabled>Replay Animation</button>
      <button id="downloadBtn" class="secondary" disabled>Download Result PNG</button>
      <span class="status" id="status">Upload a source and target image to begin.</span>
    </div>

    <div class="stage">
      <canvas id="outputCanvas" width="512" height="512"></canvas>
      <div class="scrubber">
        <span>Source</span>
        <input type="range" id="progressSlider" min="0" max="1" step="0.005" value="0" disabled />
        <span>Target</span>
      </div>
    </div>
  </div>

  <script>
    const sourceInput = document.getElementById("sourceInput");
    const targetInput = document.getElementById("targetInput");
    const gridSizeSel = document.getElementById("gridSize");
    const proxSlider = document.getElementById("proxSlider");
    const proxVal = document.getElementById("proxVal");
    const runBtn = document.getElementById("runBtn");
    const playBtn = document.getElementById("playBtn");
    const downloadBtn = document.getElementById("downloadBtn");
    const statusEl = document.getElementById("status");
    const progressSlider = document.getElementById("progressSlider");
    const outputCanvas = document.getElementById("outputCanvas");
    const ctx = outputCanvas.getContext("2d");

    let sourceImg = null;
    let targetImg = null;
    let particles = [];
    let currentGrid = 64;
    let animId = null;

    proxSlider.addEventListener("input", () => {
      proxVal.textContent = Number(proxSlider.value).toFixed(2);
    });

    function loadImage(file) {
      return new Promise((resolve, reject) => {
        const url = URL.createObjectURL(file);
        const img = new Image();
        img.onload = () => {
          URL.revokeObjectURL(url);
          resolve(img);
        };
        img.onerror = reject;
        img.src = url;
      });
    }

    sourceInput.addEventListener("change", async (e) => {
      if (e.target.files[0]) {
        sourceImg = await loadImage(e.target.files[0]);
        statusEl.textContent = targetImg
          ? "Ready! Click Generate Morph."
          : "Source loaded. Now upload a target image.";
      }
    });

    targetInput.addEventListener("change", async (e) => {
      if (e.target.files[0]) {
        targetImg = await loadImage(e.target.files[0]);
        statusEl.textContent = sourceImg
          ? "Ready! Click Generate Morph."
          : "Target loaded. Now upload a source image.";
      }
    });

    function getPixels(img, size) {
      const c = document.createElement("canvas");
      c.width = size;
      c.height = size;
      const g = c.getContext("2d");
      g.drawImage(img, 0, 0, size, size);
      return g.getImageData(0, 0, size, size).data;
    }

    // Fast luminance + chroma sort key for initial color-preserving mapping
    function colorKey(r, g, b) {
      return 0.299 * r + 0.587 * g + 0.114 * b + 0.001 * r + 0.0001 * g;
    }

    // Computes color-preserving permutation with optional proximity-aware swap refinement
    function computeAssignment(srcData, tgtData, size, proxWeight) {
      const n = size * size;
      const srcIdx = new Int32Array(n);
      const tgtIdx = new Int32Array(n);
      const srcKeys = new Float32Array(n);
      const tgtKeys = new Float32Array(n);

      for (let i = 0; i < n; i++) {
        srcIdx[i] = i;
        tgtIdx[i] = i;
        const p = i * 4;
        srcKeys[i] = colorKey(srcData[p], srcData[p + 1], srcData[p + 2]);
        tgtKeys[i] = colorKey(tgtData[p], tgtData[p + 1], tgtData[p + 2]);
      }

      // Initial exact-multiset pairing by brightness/color order
      srcIdx.sort((a, b) => srcKeys[a] - srcKeys[b]);
      tgtIdx.sort((a, b) => tgtKeys[a] - tgtKeys[b]);

      // assignment[t] = source index assigned to target cell t
      const assignment = new Int32Array(n);
      for (let k = 0; k < n; k++) {
        assignment[tgtIdx[k]] = srcIdx[k];
      }

      // Random pairwise swap optimization (minimizes color MSE + proximity_weight * spatial MSE)
      const invScale2 = 1 / (255 * 255);
      const invSize = 1 / Math.max(size - 1, 1);
      const iterations = Math.min(n * 18, 120000);

      for (let step = 0; step < iterations; step++) {
        const t1 = (Math.random() * n) | 0;
        const t2 = (Math.random() * n) | 0;
        if (t1 === t2) continue;

        const s1 = assignment[t1];
        const s2 = assignment[t2];

        const pS1 = s1 * 4, pS2 = s2 * 4;
        const pT1 = t1 * 4, pT2 = t2 * 4;

        // Current color cost
        const cCur =
          ((srcData[pS1] - tgtData[pT1]) ** 2 +
           (srcData[pS1 + 1] - tgtData[pT1 + 1]) ** 2 +
           (srcData[pS1 + 2] - tgtData[pT1 + 2]) ** 2 +
           (srcData[pS2] - tgtData[pT2]) ** 2 +
           (srcData[pS2 + 1] - tgtData[pT2 + 1]) ** 2 +
           (srcData[pS2 + 2] - tgtData[pT2 + 2]) ** 2) * invScale2;

        // Swapped color cost
        const cNew =
          ((srcData[pS2] - tgtData[pT1]) ** 2 +
           (srcData[pS2 + 1] - tgtData[pT1 + 1]) ** 2 +
           (srcData[pS2 + 2] - tgtData[pT1 + 2]) ** 2 +
           (srcData[pS1] - tgtData[pT2]) ** 2 +
           (srcData[pS1 + 1] - tgtData[pT2 + 1]) ** 2 +
           (srcData[pS1 + 2] - tgtData[pT2 + 2]) ** 2) * invScale2;

        let delta = cNew - cCur;

        if (proxWeight > 0) {
          const s1x = (s1 % size) * invSize, s1y = ((s1 / size) | 0) * invSize;
          const s2x = (s2 % size) * invSize, s2y = ((s2 / size) | 0) * invSize;
          const t1x = (t1 % size) * invSize, t1y = ((t1 / size) | 0) * invSize;
          const t2x = (t2 % size) * invSize, t2y = ((t2 / size) | 0) * invSize;

          const pCur =
            (s1x - t1x) ** 2 + (s1y - t1y) ** 2 +
            (s2x - t2x) ** 2 + (s2y - t2y) ** 2;
          const pNew =
            (s2x - t1x) ** 2 + (s2y - t1y) ** 2 +
            (s1x - t2x) ** 2 + (s1y - t2y) ** 2;

          delta += proxWeight * (pNew - pCur);
        }

        if (delta < 0) {
          assignment[t1] = s2;
          assignment[t2] = s1;
        }
      }

      const list = new Array(n);
      for (let t = 0; t < n; t++) {
        const s = assignment[t];
        const p = s * 4;
        list[t] = {
          sx: s % size,
          sy: (s / size) | 0,
          tx: t % size,
          ty: (t / size) | 0,
          r: srcData[p],
          g: srcData[p + 1],
          b: srcData[p + 2],
        };
      }
      return list;
    }

    function drawFrame(t) {
      const ease = t * t * (3 - 2 * t);
      const cell = outputCanvas.width / currentGrid;
      ctx.fillStyle = "#000";
      ctx.fillRect(0, 0, outputCanvas.width, outputCanvas.height);

      for (let i = 0; i < particles.length; i++) {
        const pt = particles[i];
        const x = (1 - ease) * pt.sx + ease * pt.tx;
        const y = (1 - ease) * pt.sy + ease * pt.ty;
        ctx.fillStyle = `rgb(${pt.r},${pt.g},${pt.b})`;
        ctx.fillRect(Math.floor(x * cell), Math.floor(y * cell), Math.ceil(cell), Math.ceil(cell));
      }
    }

    function animateMorph(durationMs = 1400) {
      if (animId) cancelAnimationFrame(animId);
      const start = performance.now();
      function step(now) {
        const t = Math.min((now - start) / durationMs, 1);
        progressSlider.value = t;
        drawFrame(t);
        if (t < 1) {
          animId = requestAnimationFrame(step);
        } else {
          animId = null;
        }
      }
      animId = requestAnimationFrame(step);
    }

    runBtn.addEventListener("click", () => {
      if (!sourceImg || !targetImg) {
        statusEl.textContent = "Please upload both a source and target image first.";
        return;
      }
      statusEl.textContent = "Computing pixel rearrangement...";
      runBtn.disabled = true;

      setTimeout(() => {
        currentGrid = parseInt(gridSizeSel.value, 10);
        const prox = parseFloat(proxSlider.value);
        const srcData = getPixels(sourceImg, currentGrid);
        const tgtData = getPixels(targetImg, currentGrid);

        particles = computeAssignment(srcData, tgtData, currentGrid, prox);
        playBtn.disabled = false;
        downloadBtn.disabled = false;
        progressSlider.disabled = false;
        runBtn.disabled = false;
        statusEl.textContent = `Done (${currentGrid}×${currentGrid} grid, exact source colors preserved).`;
        animateMorph();
      }, 20);
    });

    playBtn.addEventListener("click", () => animateMorph());

    progressSlider.addEventListener("input", () => {
      if (animId) {
        cancelAnimationFrame(animId);
        animId = null;
      }
      drawFrame(parseFloat(progressSlider.value));
    });

    downloadBtn.addEventListener("click", () => {
      drawFrame(1);
      const link = document.createElement("a");
      link.download = "trumpified.png";
      link.href = outputCanvas.toDataURL("image/png");
      link.click();
    });
  </script>
</body>
</html>
