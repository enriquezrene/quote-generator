<script setup>
import { computed, nextTick, onMounted, reactive, ref, watch } from 'vue';

const canvasRef = ref(null);
const fileInputRef = ref(null);
const previewUrl = ref('');
const status = ref('');

const frame = {
  width: 1080,
  height: 1920,
};

const quoteLayout = {
  maxWidth: 720,
  maxHeight: 1280,
  horizontalPadding: 58,
  verticalPadding: 58,
  minWidth: 360,
  minHeight: 240,
  maxFontSize: 128,
  minFontSize: 34,
};

const TIKTOK_SAFE_ZONE = {
  contentLeftMargin: 120,
  rightIconColumnWidth: 160,
  rightIconColumnMargin: 24,
  bottomCaptionHeight: 320,
};

const state = reactive({
  quote: '',
  photo: null,
  brightness: 100,
  contrast: 120,
  boxX: 138,
  boxY: 685,
  boxWidth: 600,
  boxHeight: 270,
  quoteAreaBrightness: 100,
  quoteAreaOpacity: 40,
  quoteAreaContrast: 120,
  logoText: 'DiaUno',
  logoSize: 90,
  logoColor: '#ffffff',
  fontSize: 76,
  autoFit: true,
  showTiktokGuide: false,
});

const quoteFont = computed(() => {
  return '"JetBrains Mono Variable", "JetBrains Mono", monospace';
});

const logoFont = computed(() => `400 ${state.logoSize}px Pacifico, cursive`);

function choosePhoto() {
  fileInputRef.value?.click();
}

function onPhotoSelected(event) {
  const [file] = event.target.files;
  if (!file) return;

  const reader = new FileReader();
  reader.addEventListener('load', () => {
    const image = new Image();
    image.addEventListener('load', () => {
      state.photo = image;
      previewUrl.value = reader.result;
      renderFrame();
    });
    image.src = reader.result;
  });
  reader.readAsDataURL(file);
}

function getPhotoPlacement() {
  const scale = Math.max(frame.width / state.photo.width, frame.height / state.photo.height);
  const width = state.photo.width * scale;
  const height = state.photo.height * scale;
  return {
    x: (frame.width - width) / 2,
    y: (frame.height - height) / 2,
    width,
    height,
  };
}

function createProcessedPhotoSurface(brightness, contrast, region = { x: 0, y: 0, width: frame.width, height: frame.height }) {
  const surface = document.createElement('canvas');
  surface.width = Math.max(1, Math.ceil(region.width));
  surface.height = Math.max(1, Math.ceil(region.height));
  const surfaceCtx = surface.getContext('2d', { willReadFrequently: true });
  const placement = getPhotoPlacement();
  surfaceCtx.drawImage(
    state.photo,
    placement.x - region.x,
    placement.y - region.y,
    placement.width,
    placement.height,
  );

  // Process RGB values directly instead of relying on CanvasRenderingContext2D.filter,
  // which is inconsistently applied to drawImage on some mobile browsers.
  const pixels = surfaceCtx.getImageData(0, 0, surface.width, surface.height);
  const data = pixels.data;
  const contrastFactor = contrast / 100;
  const brightnessFactor = brightness / 100;

  for (let index = 0; index < data.length; index += 4) {
    const luminance =
      (0.2126 * data[index] + 0.7152 * data[index + 1] + 0.0722 * data[index + 2]) * brightnessFactor;
    const gray = Math.max(0, Math.min(255, (luminance - 128) * contrastFactor + 128));
    data[index] = gray;
    data[index + 1] = gray;
    data[index + 2] = gray;
  }

  surfaceCtx.putImageData(pixels, 0, 0);
  return surface;
}

function drawBackground(ctx) {
  ctx.fillStyle = '#171717';
  ctx.fillRect(0, 0, frame.width, frame.height);
  if (!state.photo) return false;

  const surface = createProcessedPhotoSurface(state.brightness, state.contrast);
  ctx.drawImage(surface, 0, 0, frame.width, frame.height);
  return true;
}

const drag = { mode: null, startX: 0, startY: 0, originX: 0, originY: 0, originWidth: 0, originHeight: 0 };
function pointerPosition(event) {
  const bounds = canvasRef.value.getBoundingClientRect();
  return { x: (event.clientX - bounds.left) * frame.width / bounds.width, y: (event.clientY - bounds.top) * frame.height / bounds.height };
}
function onCanvasPointerDown(event) {
  if (!state.photo) return;
  const { x, y } = pointerPosition(event);
  const within = x >= state.boxX && x <= state.boxX + state.boxWidth && y >= state.boxY && y <= state.boxY + state.boxHeight;
  const nearRight = x >= state.boxX + state.boxWidth - 32 && y >= state.boxY && y <= state.boxY + state.boxHeight;
  const nearBottom = y >= state.boxY + state.boxHeight - 32 && x >= state.boxX && x <= state.boxX + state.boxWidth;
  drag.mode = nearRight && nearBottom ? 'resize-both' : nearRight ? 'resize-x' : nearBottom ? 'resize-y' : within ? 'box' : null;
  if (!drag.mode) return;
  drag.startX = x; drag.startY = y;
  drag.originX = state.boxX;
  drag.originY = state.boxY;
  drag.originWidth = state.boxWidth;
  drag.originHeight = state.boxHeight;
  canvasRef.value.style.cursor = drag.mode === 'resize-x' ? 'ew-resize' : drag.mode === 'resize-y' ? 'ns-resize' : drag.mode === 'resize-both' ? 'nwse-resize' : 'move';
  canvasRef.value.setPointerCapture(event.pointerId);
}
function onCanvasPointerMove(event) {
  if (!drag.mode) return;
  const { x, y } = pointerPosition(event); const dx = x - drag.startX; const dy = y - drag.startY;
  if (drag.mode === 'box') {
    state.boxX = Math.max(0, Math.min(frame.width - state.boxWidth, drag.originX + dx));
    state.boxY = Math.max(0, Math.min(frame.height - state.boxHeight, drag.originY + dy));
  } else if (drag.mode === 'resize-x' || drag.mode === 'resize-both') {
    state.boxWidth = Math.max(360, Math.min(frame.width - state.boxX, drag.originWidth + dx));
  }
  if (drag.mode === 'resize-y' || drag.mode === 'resize-both') {
    state.boxHeight = Math.max(180, Math.min(frame.height - state.boxY, drag.originHeight + dy));
  }
  renderFrame();
}
function onCanvasPointerUp() {
  drag.mode = null;
  if (canvasRef.value) canvasRef.value.style.cursor = 'default';
}

function wrapTextLine(ctx, text, maxWidth) {
  const words = text.trim().split(/[^\S\r\n]+/).filter(Boolean);
  const lines = [];
  let line = '';

  for (const word of words) {
    const testLine = line ? `${line} ${word}` : word;
    if (ctx.measureText(testLine).width <= maxWidth || !line) {
      line = testLine;
    } else {
      lines.push(line);
      line = word;
    }
  }

  if (line) lines.push(line);
  return lines;
}

function wrapText(ctx, text, maxWidth) {
  const paragraphs = text.split(/\r?\n/);

  return paragraphs.flatMap((paragraph) => {
    if (!paragraph.trim()) return [''];
    return wrapTextLine(ctx, paragraph, maxWidth);
  });
}

function fitQuote(ctx, quote, maxWidth, maxHeight) {
  const requestedSize = Number(state.fontSize);
  let size = state.autoFit ? requestedSize : Math.max(34, requestedSize);
  let lines = [];
  let lineHeight = size * 1.22;

  while (size >= 34) {
    ctx.font = `600 ${size}px ${quoteFont.value}`;
    lines = wrapText(ctx, quote, maxWidth);
    lineHeight = size * 1.22;
    if (!state.autoFit || lines.length * lineHeight <= maxHeight) break;
    size -= 2;
  }

  return { size, lines, lineHeight };
}

function updateQuoteLayout() {
  const ctx = canvasRef.value?.getContext('2d');
  if (!ctx) return;

  const quote = state.quote.trim().replace(/^["“”]+|["“”]+$/g, '') || 'Escribe tu quote aquí.';
  const previousCenterX = state.boxX + state.boxWidth / 2;
  const previousCenterY = state.boxY + state.boxHeight / 2;
  let layout = null;

  for (let size = quoteLayout.maxFontSize; size >= quoteLayout.minFontSize; size -= 2) {
    ctx.font = `600 ${size}px ${quoteFont.value}`;
    const lines = wrapText(ctx, quote, quoteLayout.maxWidth - quoteLayout.horizontalPadding * 2);
    const textWidth = Math.max(...lines.map((line) => ctx.measureText(line).width));
    const width = Math.max(
      quoteLayout.minWidth,
      Math.min(quoteLayout.maxWidth, Math.ceil(textWidth + quoteLayout.horizontalPadding * 2)),
    );
    const height = Math.max(
      quoteLayout.minHeight,
      Math.ceil(lines.length * size * 1.22 + quoteLayout.verticalPadding * 2),
    );

    if (height <= quoteLayout.maxHeight) {
      layout = { size, width, height };
      break;
    }
  }

  if (!layout) {
    layout = {
      size: quoteLayout.minFontSize,
      width: quoteLayout.maxWidth,
      height: quoteLayout.maxHeight,
    };
  }

  state.fontSize = layout.size;
  state.boxWidth = layout.width;
  state.boxHeight = layout.height;
  state.boxX = Math.max(0, Math.min(frame.width - layout.width, previousCenterX - layout.width / 2));
  state.boxY = Math.max(
    80,
    Math.min(frame.height - 320 - layout.height, previousCenterY - layout.height / 2),
  );
}

function drawCenteredText(ctx, lines, x, y, lineHeight) {
  lines.forEach((line, index) => {
    ctx.fillText(line, x, y + index * lineHeight);
  });
}

function getCtaLines(ctx, text, maxWidth) {
  const cleanText = text.trim();
  if (!cleanText) return [];

  const fontSize = 50;
  ctx.font = `600 ${fontSize}px ${quoteFont.value}`;
  return wrapText(ctx, cleanText, maxWidth).slice(0, 2);
}

function drawCta(ctx, lines, x, y) {
  if (!lines.length) return 0;

  const lineHeight = 64;
  ctx.font = `600 50px ${quoteFont.value}`;
  drawCenteredText(ctx, lines, x, y, lineHeight);
  return lines.length * lineHeight;
}

function drawBoldScriptLogo(ctx, text, x, y) {
  [[0, 0], [-1.8, 0], [1.8, 0], [0, -1.2], [0, 1.2]].forEach(([dx, dy]) => {
    ctx.fillText(text, x + dx, y + dy);
  });
}

function getSafeContentBox() {
  const safeLeft = TIKTOK_SAFE_ZONE.contentLeftMargin;
  const safeRight = frame.width - (TIKTOK_SAFE_ZONE.rightIconColumnWidth + TIKTOK_SAFE_ZONE.rightIconColumnMargin);
  return { safeWidth: safeRight - safeLeft, safeCenterX: (safeLeft + safeRight) / 2 };
}


function renderFrame() {
  const canvas = canvasRef.value;
  if (!canvas) return;

  const ctx = canvas.getContext('2d');
  canvas.width = frame.width;
  canvas.height = frame.height;

  if (!drawBackground(ctx)) {
    ctx.fillStyle = '#ffffff';
    ctx.font = '600 56px Arial, sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText('Sube una foto para comenzar', frame.width / 2, frame.height / 2);
    return;
  }

  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';

  const quotePhoto = createProcessedPhotoSurface(
    state.quoteAreaBrightness,
    state.quoteAreaContrast,
    { x: state.boxX, y: state.boxY, width: state.boxWidth, height: state.boxHeight },
  );
  ctx.drawImage(quotePhoto, state.boxX, state.boxY, state.boxWidth, state.boxHeight);
  ctx.fillStyle = `rgba(255,255,255,${state.quoteAreaOpacity / 100})`;
  ctx.fillRect(state.boxX, state.boxY, state.boxWidth, state.boxHeight);
  const cleanQuote = state.quote.trim().replace(/^["“”]+|["“”]+$/g, '') || 'Escribe tu quote aquí.';
  const padding = 58;
  const fitted = fitQuote(ctx, cleanQuote, state.boxWidth - padding * 2, state.boxHeight - padding * 2);
  ctx.font = `400 ${fitted.size}px ${quoteFont.value}`;
  ctx.fillStyle = '#111111';
  drawCenteredText(ctx, fitted.lines, state.boxX + state.boxWidth / 2,
    state.boxY + state.boxHeight / 2 - (fitted.lines.length - 1) * fitted.lineHeight / 2, fitted.lineHeight);

  const logoX = frame.width - TIKTOK_SAFE_ZONE.rightIconColumnWidth - TIKTOK_SAFE_ZONE.rightIconColumnMargin - 20;
  const logoY = frame.height - TIKTOK_SAFE_ZONE.bottomCaptionHeight - 100;
  ctx.font = logoFont.value;
  ctx.textAlign = 'right';
  ctx.fillStyle = state.logoColor;
  ctx.fillText(state.logoText, logoX - 54, logoY);
}

function canvasToBlob() {
  return new Promise((resolve) => {
    canvasRef.value.toBlob((blob) => resolve(blob), 'image/png', 1);
  });
}

async function downloadPng() {
  if (!state.photo) {
    status.value = 'Sube una foto para continuar.';
    return;
  }
  renderFrame();
  const blob = await canvasToBlob();
  if (!blob) return;

  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = 'diauno-quote-frame.png';
  link.click();
  URL.revokeObjectURL(link.href);
  status.value = 'PNG downloaded.';
}

async function copyImage() {
  if (!state.photo) {
    status.value = 'Sube una foto para continuar.';
    return;
  }
  renderFrame();
  const blob = await canvasToBlob();
  if (!blob) return;

  try {
    await navigator.clipboard.write([
      new ClipboardItem({ [blob.type]: blob }),
    ]);
    status.value = 'Image copied to clipboard.';
  } catch {
    status.value = 'Clipboard copy is not available in this browser.';
  }
}

async function shareImage() {
  if (!state.photo) {
    status.value = 'Sube una foto para continuar.';
    return;
  }
  renderFrame();
  const blob = await canvasToBlob();
  if (!blob) return;

  const file = new File([blob], 'diauno-quote-frame.png', {
    type: 'image/png',
  });

  if (navigator.canShare?.({ files: [file] })) {
    await navigator.share({
      files: [file],
      title: 'DiaUno Quote Frame',
    });
    status.value = 'Share sheet opened.';
  } else {
    status.value = 'Sharing files is not available in this browser.';
  }
}

watch(
  state,
  () => {
    status.value = '';
    nextTick(renderFrame);
  },
  { deep: true },
);

watch(() => state.quote, updateQuoteLayout);

onMounted(() => {
  document.fonts?.ready.then(() => {
    updateQuoteLayout();
    renderFrame();
  });
  renderFrame();
});
</script>

<template>
  <main class="app-shell">
    <section class="preview-panel" aria-label="Quote frame preview">
      <div class="preview-toolbar">
        <div>
          <p class="eyebrow">1080 x 1920</p>
          <h1>DiaUno Frame</h1>
        </div>
        <div class="toolbar-actions">
          <button type="button" class="icon-button" @click="copyImage" aria-label="Copy image" :disabled="!state.photo">
            Copy
          </button>
          <button type="button" class="primary-button" @click="downloadPng" :disabled="!state.photo">
            Download PNG
          </button>
        </div>
      </div>

      <div class="phone-stage">
        <div class="canvas-frame">
          <canvas
            ref="canvasRef"
            aria-label="Generated DiaUno quote frame"
            @pointerdown="onCanvasPointerDown"
            @pointermove="onCanvasPointerMove"
            @pointerup="onCanvasPointerUp"
            @pointercancel="onCanvasPointerUp"
          ></canvas>
          <div class="box-resize-handle box-resize-handle--right" :style="{ left: `${(state.boxX + state.boxWidth - 6) / frame.width * 100}%`, top: `${(state.boxY + state.boxHeight / 2 - 18) / frame.height * 100}%` }" aria-hidden="true"></div>
          <div class="box-resize-handle box-resize-handle--bottom" :style="{ left: `${(state.boxX + state.boxWidth / 2 - 18) / frame.width * 100}%`, top: `${(state.boxY + state.boxHeight - 6) / frame.height * 100}%` }" aria-hidden="true"></div>
          <div class="box-resize-handle box-resize-handle--corner" :style="{ left: `${(state.boxX + state.boxWidth - 18) / frame.width * 100}%`, top: `${(state.boxY + state.boxHeight - 18) / frame.height * 100}%` }" aria-hidden="true"></div>
          <div v-if="state.showTiktokGuide" class="tiktok-guide" aria-hidden="true">
            <div class="tiktok-guide__safe-outline"></div>
            <div class="tiktok-guide__icon-rail">
              <div class="tiktok-guide__icon tiktok-guide__icon--avatar">🙂</div>
              <div class="tiktok-guide__icon">
                <span>♡</span>
                <span class="tiktok-guide__icon-count">12.3K</span>
              </div>
              <div class="tiktok-guide__icon">
                <span>💬</span>
                <span class="tiktok-guide__icon-count">248</span>
              </div>
              <div class="tiktok-guide__icon">
                <span>🔖</span>
                <span class="tiktok-guide__icon-count">96</span>
              </div>
              <div class="tiktok-guide__icon">
                <span>↗</span>
                <span class="tiktok-guide__icon-count">Share</span>
              </div>
              <div class="tiktok-guide__icon tiktok-guide__icon--disc">🎵</div>
            </div>
            <div class="tiktok-guide__caption-zone">
              <span class="tiktok-guide__caption-line">@username</span>
              <span class="tiktok-guide__caption-line tiktok-guide__caption-line--muted">
                Caption text goes here #hashtag
              </span>
            </div>
          </div>
        </div>
      </div>

      <div class="share-row">
        <button type="button" class="secondary-button" @click="shareImage" :disabled="!state.photo">
          Share
        </button>
        <p role="status">{{ status }}</p>
      </div>
    </section>

    <aside class="controls-panel" aria-label="Quote and photo">
      <fieldset>
        <legend>Foto</legend>
        <input
          ref="fileInputRef"
          type="file"
          accept="image/*"
          class="hidden-input"
          @change="onPhotoSelected"
        />
        <button type="button" class="secondary-button" @click="choosePhoto">
          {{ previewUrl ? 'Cambiar foto' : 'Subir una foto' }}
        </button>
        <p v-if="!previewUrl" class="field-hint">Sube una foto para crear tu imagen.</p>
      </fieldset>
      <label class="field">
        <span>Frase</span>
        <textarea v-model="state.quote" rows="6" />
      </label>
      <fieldset>
        <legend>Quote background · Transparent</legend>
        <label class="range-field">
          <span>Brillo {{ state.quoteAreaBrightness }}%</span>
          <input v-model.number="state.quoteAreaBrightness" min="25" max="175" step="5" type="range" />
        </label>
        <label class="range-field">
          <span>Opacidad {{ state.quoteAreaOpacity }}%</span>
          <input v-model.number="state.quoteAreaOpacity" min="0" max="100" step="5" type="range" />
        </label>
        <label class="range-field">
          <span>Contraste {{ state.quoteAreaContrast }}%</span>
          <input v-model.number="state.quoteAreaContrast" min="25" max="200" step="5" type="range" />
        </label>
      </fieldset>
      <fieldset>
        <legend>Logo color</legend>
        <div class="segmented segmented--pair">
          <label>
            <input v-model="state.logoColor" type="radio" value="#ffffff" />
            <span>White</span>
          </label>
          <label>
            <input v-model="state.logoColor" type="radio" value="#111111" />
            <span>Black</span>
          </label>
        </div>
      </fieldset>
      <fieldset>
        <legend>Preview Guides</legend>
        <label class="toggle-row">
          <input v-model="state.showTiktokGuide" type="checkbox" />
          <span>Show TikTok UI guide</span>
        </label>
      </fieldset>
    </aside>
  </main>
</template>
