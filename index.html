<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ZIMMER.SYS // Cinematic Synth MIDI Terminal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --neon-green: #00ff41;
      --neon-green-dim: rgba(0, 255, 65, 0.25);
      --neon-cyan: #00f3ff;
      --neon-amber: #ffb000;
      --bg-black: #030704;
      --panel-bg: rgba(4, 14, 7, 0.88);
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 0;
      background-color: var(--bg-black);
      color: var(--neon-green);
      font-family: 'Fira Code', 'Courier New', Courier, monospace;
      overflow-x: hidden;
      min-height: 100vh;
      text-shadow: 0 0 5px rgba(0, 255, 65, 0.45);
    }

    /* Subtle CRT scanlines overlay */
    .crt-overlay {
      pointer-events: none;
      position: fixed;
      inset: 0;
      z-index: 50;
      background:
        linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.22) 50%),
        linear-gradient(90deg, rgba(255, 0, 0, 0.03), rgba(0, 255, 0, 0.015), rgba(0, 0, 255, 0.03));
      background-size: 100% 3px, 4px 100%;
    }

    /* CRT vignette */
    .crt-vignette {
      pointer-events: none;
      position: fixed;
      inset: 0;
      z-index: 49;
      background: radial-gradient(circle at center, transparent 58%, rgba(0, 0, 0, 0.72) 100%);
    }

    .terminal-panel {
      background: var(--panel-bg);
      border: 1px solid rgba(0, 255, 65, 0.55);
      box-shadow: 0 0 14px rgba(0, 255, 65, 0.12), inset 0 0 12px rgba(0, 255, 65, 0.05);
    }

    .terminal-panel-cyan {
      background: rgba(2, 12, 14, 0.88);
      border: 1px solid rgba(0, 243, 255, 0.55);
      box-shadow: 0 0 14px rgba(0, 243, 255, 0.12), inset 0 0 12px rgba(0, 243, 255, 0.05);
    }

    .glow-text-green {
      text-shadow: 0 0 8px rgba(0, 255, 65, 0.8), 0 0 18px rgba(0, 255, 65, 0.35);
    }

    .glow-text-cyan {
      color: var(--neon-cyan);
      text-shadow: 0 0 8px rgba(0, 243, 255, 0.8), 0 0 18px rgba(0, 243, 255, 0.35);
    }

    .hacker-btn {
      border: 1px solid var(--neon-green);
      background: rgba(0, 255, 65, 0.08);
      color: var(--neon-green);
      transition: all 0.15s ease;
      cursor: pointer;
    }

    .hacker-btn:hover {
      background: var(--neon-green);
      color: #020804;
      box-shadow: 0 0 16px rgba(0, 255, 65, 0.75);
      text-shadow: none;
    }

    .hacker-btn.active {
      background: var(--neon-green);
      color: #020804;
      font-weight: 700;
      box-shadow: 0 0 14px rgba(0, 255, 65, 0.65);
      text-shadow: none;
    }

    .hacker-btn-cyan {
      border: 1px solid var(--neon-cyan);
      background: rgba(0, 243, 255, 0.08);
      color: var(--neon-cyan);
      text-shadow: 0 0 6px rgba(0, 243, 255, 0.6);
      transition: all 0.15s ease;
      cursor: pointer;
    }

    .hacker-btn-cyan:hover {
      background: var(--neon-cyan);
      color: #010a0c;
      box-shadow: 0 0 16px rgba(0, 243, 255, 0.8);
      text-shadow: none;
    }

    /* Custom retro range slider */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 6px;
      background: #06210c;
      border: 1px solid rgba(0, 255, 65, 0.5);
      outline: none;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 14px;
      height: 18px;
      background: var(--neon-green);
      border: 1px solid #000;
      box-shadow: 0 0 8px var(--neon-green);
      cursor: pointer;
    }

    input[type="range"]::-moz-range-thumb {
      width: 14px;
      height: 18px;
      background: var(--neon-green);
      border: 1px solid #000;
      box-shadow: 0 0 8px var(--neon-green);
      cursor: pointer;
    }

    select {
      background: #031106;
      border: 1px solid rgba(0, 255, 65, 0.6);
      color: var(--neon-green);
      outline: none;
      font-family: inherit;
    }

    select:focus {
      border-color: var(--neon-cyan);
      box-shadow: 0 0 8px rgba(0, 243, 255, 0.45);
    }

    .cursor-blink {
      display: inline-block;
      width: 9px;
      height: 1.05em;
      background: var(--neon-green);
      vertical-align: -0.15em;
      animation: blink 1s step-end infinite;
    }

    @keyframes blink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    /* Retro scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #020804;
    }
    ::-webkit-scrollbar-thumb {
      background: #0f5722;
      border: 1px solid var(--neon-green);
    }

    canvas {
      display: block;
      width: 100%;
    }
  </style>
</head>
<body class="p-3 sm:p-5">
  <!-- CRT Overlays -->
  <div class="crt-overlay"></div>
  <div class="crt-vignette"></div>

  <div class="max-w-7xl mx-auto relative z-10 space-y-4">
    <!-- ASCII Header -->
    <header class="terminal-panel p-3 sm:p-4 rounded">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <div class="overflow-x-auto">
          <pre class="text-[9px] sm:text-[11px] leading-tight glow-text-green font-bold whitespace-pre">
███████╗██╗███╗   ███╗███╗   ███╗███████╗██████╗    ███████╗██╗   ██╗███████╗
╚══███╔╝██║████╗ ████║████╗ ████║██╔════╝██╔══██╗   ██╔════╝╚██╗ ██╔╝██╔════╝
  ███╔╝ ██║██╔████╔██║██╔████╔██║█████╗  ██████╔╝   ███████╗ ╚████╔╝ ███████╗
 ███╔╝  ██║██║╚██╔╝██║██║╚██╔╝██║██╔══╝  ██╔══██╗   ╚════██║  ╚██╔╝  ╚════██║
███████╗██║██║ ╚═╝ ██║██║ ╚═╝ ██║███████╗██║  ██║██╗███████║   ██║   ███████║
╚══════╝╚═╝╚═╝     ╚═╝╚═╝     ╚═╝╚══════╝╚═╝  ╚═╝╚═╝╚══════╝   ╚═╝   ╚══════╝</pre>
        </div>
        <div class="text-xs sm:text-sm space-y-1 shrink-0 border-l-0 lg:border-l border-green-500/40 lg:pl-4">
          <div class="glow-text-cyan font-bold">CINEMATIC SYNTH-ORCHESTRA MIDI KERNEL v9.4</div>
          <div class="text-green-400/90">SMF-1 MULTI-TRACK ENCODER // WEB AUDIO CS-80 ENGINE</div>
          <div class="text-xs text-green-300/80">
            STATUS: <span id="systemStatus" class="text-green-300 font-bold">READY</span>
            <span class="cursor-blink ml-1"></span>
          </div>
        </div>
      </div>
    </header>

    <!-- Preset Modes -->
    <section class="terminal-panel p-3 sm:p-4 rounded">
      <div class="flex items-center justify-between mb-2">
        <h2 class="text-xs sm:text-sm font-bold tracking-wider uppercase glow-text-green">&gt; SELECT SCORE_PRESET.CFG</h2>
        <span class="text-[11px] text-cyan-300/90 hidden sm:inline">[MODE: HARMONIC_MATRIX]</span>
      </div>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-2">
        <button data-preset="braaam" class="preset-btn hacker-btn active px-3 py-2.5 rounded text-xs text-left">
          <div class="font-bold">[01] BRAAAM</div>
          <div class="text-[10px] opacity-80">INCEPTION // Low Brass</div>
        </button>
        <button data-preset="time" class="preset-btn hacker-btn px-3 py-2.5 rounded text-xs text-left">
          <div class="font-bold">[02] TIME</div>
          <div class="text-[10px] opacity-80">INTERSTELLAR // Arp Pulse</div>
        </button>
        <button data-preset="dune" class="preset-btn hacker-btn px-3 py-2.5 rounded text-xs text-left">
          <div class="font-bold">[03] DUNE</div>
          <div class="text-[10px] opacity-80">SPICE // Phrygian Drone</div>
        </button>
        <button data-preset="bladerunner" class="preset-btn hacker-btn px-3 py-2.5 rounded text-xs text-left">
          <div class="font-bold">[04] BLADE RUNNER</div>
          <div class="text-[10px] opacity-80">2049 // CS-80 Brass Swell</div>
        </button>
        <button data-preset="random" id="randomPresetBtn" class="preset-btn hacker-btn-cyan px-3 py-2.5 rounded text-xs text-left">
          <div class="font-bold">[??] RANDOM OVERRIDE</div>
          <div class="text-[10px] opacity-80">FULL CHAOS PROTOCOL</div>
        </button>
      </div>
    </section>

    <!-- Main Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
      <!-- Left Control Column -->
      <aside class="lg:col-span-4 space-y-4">
        <!-- Parameters -->
        <div class="terminal-panel p-3 sm:p-4 rounded space-y-3">
          <h2 class="text-xs sm:text-sm font-bold tracking-wider uppercase glow-text-green">&gt; SYNTH_PARAMETERS</h2>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="keySelect" class="block text-[11px] mb-1 text-green-300/90">ROOT KEY</label>
              <select id="keySelect" class="w-full px-2 py-1.5 rounded text-xs">
                <option value="C">C</option>
                <option value="C#">C#</option>
                <option value="D" selected>D</option>
                <option value="Eb">Eb</option>
                <option value="E">E</option>
                <option value="F">F</option>
                <option value="F#">F#</option>
                <option value="G">G</option>
                <option value="Ab">Ab</option>
                <option value="A">A</option>
                <option value="Bb">Bb</option>
                <option value="B">B</option>
              </select>
            </div>

            <div>
              <label for="scaleSelect" class="block text-[11px] mb-1 text-green-300/90">SCALE / MODE</label>
              <select id="scaleSelect" class="w-full px-2 py-1.5 rounded text-xs">
                <option value="natural_minor">Natural Minor</option>
                <option value="harmonic_minor">Harmonic Minor</option>
                <option value="dorian">Dorian</option>
                <option value="phrygian_dominant">Phrygian Dominant</option>
                <option value="suspended">Suspended / Ambient</option>
              </select>
            </div>
          </div>

          <div>
            <div class="flex justify-between text-[11px] mb-1">
              <span class="text-green-300/90">TEMPO (BPM)</span>
              <span id="bpmValue" class="glow-text-cyan font-bold">78 BPM</span>
            </div>
            <input id="bpmSlider" type="range" min="50" max="140" value="78" />
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="barsSelect" class="block text-[11px] mb-1 text-green-300/90">DURATION (BARS)</label>
              <select id="barsSelect" class="w-full px-2 py-1.5 rounded text-xs">
                <option value="4">4 Bars (Short Cue)</option>
                <option value="8" selected>8 Bars (Teaser)</option>
                <option value="16">16 Bars (Main Theme)</option>
                <option value="32">32 Bars (Epic Suite)</option>
              </select>
            </div>
            <div>
              <div class="flex justify-between text-[11px] mb-1">
                <span class="text-green-300/90">INTENSITY</span>
                <span id="intensityValue" class="glow-text-cyan font-bold">75%</span>
              </div>
              <input id="intensitySlider" type="range" min="15" max="100" value="75" class="mt-2" />
            </div>
          </div>

          <div class="pt-2 border-t border-green-500/30">
            <div class="text-[11px] text-green-300/90 mb-2">ACTIVE ORCHESTRAL / SYNTH LAYERS</div>
            <div id="trackToggles" class="grid grid-cols-1 gap-1.5 text-xs">
              <!-- Populated by JS -->
            </div>
          </div>

          <div class="pt-2 flex flex-col gap-2">
            <button id="randomizeBtn" class="hacker-btn-cyan w-full py-2.5 rounded text-xs font-bold tracking-wider">
              &gt; INITIATE RANDOMIZE SEQUENCE
            </button>
            <button id="generateBtn" class="hacker-btn w-full py-2 rounded text-xs font-bold tracking-wider">
              &gt; RECOMPILE MIDI MATRIX
            </button>
          </div>
        </div>

        <!-- Transport & MIDI Export -->
        <div class="terminal-panel-cyan p-3 sm:p-4 rounded space-y-3">
          <h2 class="text-xs sm:text-sm font-bold tracking-wider uppercase glow-text-cyan">&gt; TRANSPORT &amp; EXPORT</h2>

          <div class="grid grid-cols-2 gap-2">
            <button id="playBtn" class="hacker-btn py-2.5 rounded text-xs font-bold">
              ▶ PLAY PREVIEW
            </button>
            <button id="stopBtn" class="hacker-btn py-2.5 rounded text-xs font-bold">
              ■ STOP
            </button>
          </div>

          <div class="text-[11px] flex justify-between items-center bg-black/50 px-2.5 py-1.5 rounded border border-cyan-500/30">
            <span>POSITION: <strong id="stepReadout" class="text-cyan-300">BAR 01 / 08</strong></span>
            <span>NOTES: <strong id="noteCountReadout" class="text-green-300">0</strong></span>
          </div>

          <button id="downloadFullBtn" class="hacker-btn-cyan w-full py-3 rounded text-xs font-bold tracking-wider">
            ⬇ DOWNLOAD FULL MULTI-TRACK .MID
          </button>

          <div class="pt-2 border-t border-cyan-500/30">
            <div class="text-[10px] text-cyan-300/90 mb-1.5">DOWNLOAD INDIVIDUAL STEMS (.MID):</div>
            <div id="stemDownloads" class="grid grid-cols-2 gap-1.5">
              <!-- Populated by JS -->
            </div>
          </div>
        </div>
      </aside>

      <!-- Right Visualizer & Terminal Column -->
      <main class="lg:col-span-8 space-y-4">
        <!-- Oscilloscope & Spectrum -->
        <div class="terminal-panel p-3 sm:p-4 rounded">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <h2 class="text-xs sm:text-sm font-bold tracking-wider uppercase glow-text-green">&gt; SIGNAL_OSCILLOSCOPE &amp; FFT_ANALYZER</h2>
            <div class="text-[11px] text-cyan-300/90" id="progressionReadout">CHORDS: Dm - Bb - Gm - A</div>
          </div>
          <div class="bg-black/90 border border-green-500/40 rounded overflow-hidden">
            <canvas id="scopeCanvas" class="h-32 sm:h-36"></canvas>
          </div>
        </div>

        <!-- Piano Roll Visualizer -->
        <div class="terminal-panel p-3 sm:p-4 rounded">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <h2 class="text-xs sm:text-sm font-bold tracking-wider uppercase glow-text-green">&gt; SEQUENCE_PIANO_ROLL.GRID</h2>
            <div class="flex flex-wrap gap-2 text-[10px]">
              <span class="px-1.5 py-0.5 border border-green-400/50 rounded text-green-300">SUB</span>
              <span class="px-1.5 py-0.5 border border-amber-400/50 rounded text-amber-300">BRAAAM</span>
              <span class="px-1.5 py-0.5 border border-cyan-400/50 rounded text-cyan-300">ARP</span>
              <span class="px-1.5 py-0.5 border border-emerald-400/50 rounded text-emerald-300">PAD</span>
              <span class="px-1.5 py-0.5 border border-fuchsia-400/50 rounded text-fuchsia-300">LEAD</span>
              <span class="px-1.5 py-0.5 border border-red-400/50 rounded text-red-300">TIMP</span>
            </div>
          </div>
          <div class="bg-black/95 border border-green-500/40 rounded overflow-hidden">
            <canvas id="pianoRollCanvas" class="h-64 sm:h-72"></canvas>
          </div>
        </div>

        <!-- Terminal Log -->
        <div class="terminal-panel p-3 sm:p-4 rounded">
          <div class="flex items-center justify-between mb-2">
            <h2 class="text-xs sm:text-sm font-bold tracking-wider uppercase glow-text-green">&gt; SYSTEM_CONSOLE.LOG</h2>
            <button id="clearLogBtn" class="text-[10px] text-green-300/70 hover:text-green-200 underline">CLEAR</button>
          </div>
          <div id="terminalLog" class="bg-black/90 border border-green-500/35 rounded p-2.5 h-36 overflow-y-auto text-[11px] leading-relaxed space-y-0.5">
          </div>
        </div>
      </main>
    </div>

    <footer class="text-center text-[10px] text-green-500/70 py-2">
      ZIMMER.SYS // PURE JS SMF-1 MIDI ENCODER // NO EXTERNAL MIDI LIBRARIES REQUIRED // AUDIO VIA WEB AUDIO API
    </footer>
  </div>

  <script>
    /**
     * =========================================================================
     * 1. MUSIC THEORY, PRESETS & TRACK DEFINITIONS
     * =========================================================================
     */
    const NOTE_NAMES = ['C', 'C#', 'D', 'Eb', 'E', 'F', 'F#', 'G', 'Ab', 'A', 'Bb', 'B'];
    const NOTE_TO_SEMI = {
      'C': 0, 'C#': 1, 'D': 2, 'Eb': 3, 'E': 4, 'F': 5,
      'F#': 6, 'G': 7, 'Ab': 8, 'A': 9, 'Bb': 10, 'B': 11
    };

    const SCALES = {
      natural_minor:     { name: 'Natural Minor',     intervals: [0, 2, 3, 5, 7, 8, 10] },
      harmonic_minor:    { name: 'Harmonic Minor',    intervals: [0, 2, 3, 5, 7, 8, 11] },
      dorian:            { name: 'Dorian',            intervals: [0, 2, 3, 5, 7, 9, 10] },
      phrygian_dominant: { name: 'Phrygian Dominant', intervals: [0, 1, 4, 5, 7, 8, 10] },
      suspended:         { name: 'Suspended / Ambient', intervals: [0, 2, 5, 7, 9, 10, 12] }
    };

    const TRACK_DEFS = [
      { id: 'sub',   name: 'Sub-Bass Drone',        gmProgram: 39, channel: 0, color: '#00ff41', enabled: true },
      { id: 'braaam',name: 'Low Brass / BRAAAM',    gmProgram: 62, channel: 1, color: '#ffb000', enabled: true },
      { id: 'arp',   name: 'Arpeggio / Pulse',      gmProgram: 81, channel: 2, color: '#00f3ff', enabled: true },
      { id: 'pad',   name: 'Strings / Pad',         gmProgram: 48, channel: 3, color: '#34d399', enabled: true },
      { id: 'lead',  name: 'High Synth Lead',       gmProgram: 80, channel: 4, color: '#e879f9', enabled: true },
      { id: 'timp',  name: 'Timpani / Sub-Perc',    gmProgram: 47, channel: 5, color: '#f87171', enabled: true }
    ];

    const PRESETS = {
      braaam: {
        label: 'BRAAAM (INCEPTION)',
        key: 'D',
        scale: 'natural_minor',
        bpm: 72,
        bars: 8,
        intensity: 85,
        prog: [0, 5, 3, 4], // i - VI - iv - v
        tracks: { sub: true, braaam: true, arp: true, pad: true, lead: false, timp: true }
      },
      time: {
        label: 'TIME (INTERSTELLAR)',
        key: 'A',
        scale: 'natural_minor',
        bpm: 64,
        bars: 8,
        intensity: 70,
        prog: [0, 4, 6, 3], // i - v - VII - iv
        tracks: { sub: true, braaam: false, arp: true, pad: true, lead: true, timp: false }
      },
      dune: {
        label: 'DUNE (SPICE)',
        key: 'C',
        scale: 'phrygian_dominant',
        bpm: 84,
        bars: 8,
        intensity: 90,
        prog: [0, 1, 0, 6], // I - bII - I - bvii
        tracks: { sub: true, braaam: true, arp: true, pad: true, lead: true, timp: true }
      },
      bladerunner: {
        label: 'BLADE RUNNER 2049',
        key: 'C#',
        scale: 'dorian',
        bpm: 68,
        bars: 8,
        intensity: 78,
        prog: [0, 5, 2, 4],
        tracks: { sub: true, braaam: true, arp: false, pad: true, lead: true, timp: true }
      }
    };

    const APP_STATE = {
      preset: 'braaam',
      key: 'D',
      scale: 'natural_minor',
      bpm: 72,
      bars: 8,
      intensity: 85,
      chordProgression: [0, 5, 3, 4],
      tracks: {}, // id -> array of { midi, startBeat, durationBeats, velocity }
      isPlaying: false,
      startTimeAudio: 0,
      playheadBeat: 0,
      rafId: null,
      scheduledNodes: [],
      audioCtx: null,
      masterGain: null,
      analyser: null,
      reverbNode: null
    };

    /**
     * =========================================================================
     * 2. TERMINAL LOGGING & UI HELPERS
     * =========================================================================
     */
    const logEl = document.getElementById('terminalLog');
    const statusEl = document.getElementById('systemStatus');

    function logMsg(text, type = 'ok') {
      const time = new Date().toTimeString().split(' ')[0];
      const line = document.createElement('div');
      let prefix = '[OK]';
      let colorClass = 'text-green-400';
      if (type === 'info') { prefix = '[INFO]'; colorClass = 'text-cyan-300'; }
      if (type === 'warn') { prefix = '[WARN]'; colorClass = 'text-amber-300'; }
      if (type === 'err')  { prefix = '[ERR]';  colorClass = 'text-red-400'; }
      line.className = colorClass;
      line.textContent = `[${time}] ${prefix} ${text}`;
      logEl.appendChild(line);
      logEl.scrollTop = logEl.scrollHeight;
    }

    function setStatus(text) {
      statusEl.textContent = text;
    }

    function midiToNoteName(midi) {
      const octave = Math.floor(midi / 12) - 1;
      return `${NOTE_NAMES[midi % 12]}${octave}`;
    }

    function midiToFreq(midi) {
      return 440 * Math.pow(2, (midi - 69) / 12);
    }

    function getScaleMidi(degree, octave) {
      const scale = SCALES[APP_STATE.scale].intervals;
      const rootSemi = NOTE_TO_SEMI[APP_STATE.key];
      const len = scale.length;
      const wrappedDeg = ((degree % len) + len) % len;
      const octaveOffset = Math.floor(degree / len);
      return 12 * (octave + 1 + octaveOffset) + rootSemi + scale[wrappedDeg];
    }

    function getChordDisplayNames() {
      const rootSemi = NOTE_TO_SEMI[APP_STATE.key];
      const scale = SCALES[APP_STATE.scale].intervals;
      return APP_STATE.chordProgression.map(deg => {
        const idx = ((deg % scale.length) + scale.length) % scale.length;
        const n = NOTE_NAMES[(rootSemi + scale[idx]) % 12];
        const third = scale[(idx + 2) % scale.length] - scale[idx];
        const normThird = ((third % 12) + 12) % 12;
        const suffix = normThird === 3 ? 'm' : (normThird === 4 ? '' : 'sus');
        return `${n}${suffix}`;
      }).join(' - ');
    }

    /**
     * =========================================================================
     * 3. PROCEDURAL CINEMATIC SEQUENCE GENERATOR
     * =========================================================================
     */
    function generateSequence() {
      const { bars, intensity, chordProgression, preset } = APP_STATE;
      const complexity = intensity / 100;
      const totalBeats = bars * 4;
      const trackNotes = {
        sub: [], braaam: [], arp: [], pad: [], lead: [], timp: []
      };

      const progLen = chordProgression.length;
      for (let bar = 0; bar < bars; bar++) {
        const barStart = bar * 4;
        const deg = chordProgression[bar % progLen];
        const rootMidiLow = getScaleMidi(deg, 1); // C1-B1 range
        const rootMidiBass = getScaleMidi(deg, 2);
        const fifthMidiLow = getScaleMidi(deg + 4, 1);
        const triad = [
          getScaleMidi(deg, 3),
          getScaleMidi(deg + 2, 3),
          getScaleMidi(deg + 4, 3),
          getScaleMidi(deg + 7, 3) // octave root
        ];

        // 1. Sub-Bass Drone
        if (isTrackEnabled('sub')) {
          trackNotes.sub.push({
            midi: rootMidiLow,
            startBeat: barStart,
            durationBeats: 3.9,
            velocity: Math.round(92 + complexity * 26)
          });
          if (complexity > 0.7 && bar % 2 === 1) {
            trackNotes.sub.push({
              midi: rootMidiLow + 12,
              startBeat: barStart + 2,
              durationBeats: 1.85,
              velocity: 78
            });
          }
        }

        // 2. Low Brass / BRAAAM
        if (isTrackEnabled('braaam')) {
          const isBraaamBar = preset === 'braaam' ? (bar % 2 === 0) : (bar % 2 === 0 || (complexity > 0.75 && bar === bars - 1));
          if (isBraaamBar) {
            const hitDur = preset === 'bladerunner' ? 3.8 : 2.8;
            trackNotes.braaam.push({
              midi: rootMidiBass,
              startBeat: barStart,
              durationBeats: hitDur,
              velocity: Math.round(100 + complexity * 27)
            });
            trackNotes.braaam.push({
              midi: fifthMidiLow + 12,
              startBeat: barStart + 0.02, // tiny humanize offset
              durationBeats: hitDur,
              velocity: Math.round(88 + complexity * 25)
            });
            if (preset === 'braaam' && complexity > 0.6) {
              trackNotes.braaam.push({
                midi: rootMidiBass - 12,
                startBeat: barStart,
                durationBeats: hitDur,
                velocity: 115
              });
            }
          }
        }

        // 3. Arpeggio / Pulse (Interstellar-style ticking 8ths/16ths)
        if (isTrackEnabled('arp')) {
          const stepsPerBeat = (preset === 'time' || complexity > 0.65) ? 2 : 1;
          const totalSteps = 4 * stepsPerBeat;
          const stepDur = 1 / stepsPerBeat;
          const pattern = preset === 'dune' ? [0, 1, 0, 2, 0, 1, 3, 2] : [0, 2, 3, 2, 1, 2, 3, 0];
          for (let s = 0; s < totalSteps; s++) {
            const patIdx = pattern[s % pattern.length];
            const noteMidi = triad[patIdx] + (preset === 'time' ? 12 : 0);
            const velBase = s % 2 === 0 ? 84 : 62;
            trackNotes.arp.push({
              midi: noteMidi,
              startBeat: barStart + s * stepDur,
              durationBeats: stepDur * 0.72,
              velocity: Math.min(127, Math.round(velBase + complexity * 24))
            });
          }
        }

        // 4. Strings / Pad
        if (isTrackEnabled('pad')) {
          [triad[0], triad[1], triad[2]].forEach((m, idx) => {
            trackNotes.pad.push({
              midi: m + (idx === 2 ? 12 : 0),
              startBeat: barStart,
              durationBeats: 3.92,
              velocity: Math.round(62 + complexity * 30)
            });
          });
        }

        // 5. High Synth Lead (Sparse emotional motif)
        if (isTrackEnabled('lead')) {
          const leadStart = barStart + (bar % 2 === 0 ? 0.5 : 1.0);
          const leadMidi1 = getScaleMidi(deg + (bar % 2 === 0 ? 4 : 2), 5);
          const leadMidi2 = getScaleMidi(deg + (bar % 2 === 0 ? 3 : 0), 5);
          if (Math.random() < 0.75 + complexity * 0.2) {
            trackNotes.lead.push({
              midi: leadMidi1,
              startBeat: leadStart,
              durationBeats: 1.4,
              velocity: Math.round(80 + complexity * 32)
            });
            trackNotes.lead.push({
              midi: leadMidi2,
              startBeat: leadStart + 1.5,
              durationBeats: 1.9,
              velocity: Math.round(72 + complexity * 26)
            });
          }
        }

        // 6. Timpani / Sub-Percussion
        if (isTrackEnabled('timp')) {
          // Beat 1 heavy hit
          trackNotes.timp.push({
            midi: rootMidiLow + 12,
            startBeat: barStart,
            durationBeats: 0.9,
            velocity: Math.round(108 + complexity * 19)
          });
          if (preset === 'dune' || complexity > 0.55) {
            trackNotes.timp.push({
              midi: rootMidiLow + 12,
              startBeat: barStart + 1.5,
              durationBeats: 0.5,
              velocity: 84
            });
            trackNotes.timp.push({
              midi: fifthMidiLow + 12,
              startBeat: barStart + 2.5,
              durationBeats: 0.6,
              velocity: 92
            });
          }
          if (complexity > 0.75 && bar % 2 === 1) {
            trackNotes.timp.push({
              midi: rootMidiLow + 12,
              startBeat: barStart + 3.5,
              durationBeats: 0.4,
              velocity: 100
            });
          }
        }
      }

      APP_STATE.tracks = trackNotes;
      const totalNotes = Object.values(trackNotes).reduce((sum, arr) => sum + arr.length, 0);
      document.getElementById('noteCountReadout').textContent = totalNotes;
      document.getElementById('progressionReadout').textContent = `CHORDS: ${getChordDisplayNames()}`;
      document.getElementById('stepReadout').textContent = `BAR 01 / ${String(bars).padStart(2, '0')}`;

      drawPianoRoll();
      logMsg(`Compiled ${totalNotes} MIDI events across ${bars} bars (${APP_STATE.key} ${SCALES[APP_STATE.scale].name}).`);
    }

    function isTrackEnabled(id) {
      const def = TRACK_DEFS.find(t => t.id === id);
      return def ? def.enabled : false;
    }

    /**
     * =========================================================================
     * 4. PURE JAVASCRIPT STANDARD MIDI FILE (SMF FORMAT 1) ENCODER
     * =========================================================================
     */
    function writeVarLen(value) {
      const buffer = [];
      let v = value & 0x7F;
      buffer.unshift(v);
      while ((value >>= 7) > 0) {
        buffer.unshift((value & 0x7F) | 0x80);
      }
      return buffer;
    }

    function writeUInt32(val) {
      return [(val >> 24) & 0xFF, (val >> 16) & 0xFF, (val >> 8) & 0xFF, val & 0xFF];
    }

    function writeUInt16(val) {
      return [(val >> 8) & 0xFF, val & 0xFF];
    }

    function stringToBytes(str) {
      return Array.from(str).map(c => c.charCodeAt(0) & 0x7F);
    }

    function buildTrackChunk(trackName, channel, gmProgram, notes, ppq, isTempoTrack = false, bpm = 72) {
      const events = [];

      if (isTempoTrack) {
        const microsecondsPerQuarter = Math.round(60000000 / bpm);
        events.push({
          tick: 0,
          bytes: [0xFF, 0x51, 0x03, (microsecondsPerQuarter >> 16) & 0xFF, (microsecondsPerQuarter >> 8) & 0xFF, microsecondsPerQuarter & 0xFF]
        });
        events.push({
          tick: 0,
          bytes: [0xFF, 0x58, 0x04, 4, 2, 24, 8] // 4/4 time signature
        });
      }

      // Track Name Meta Event
      const nameBytes = stringToBytes(trackName);
      events.push({
        tick: 0,
        bytes: [0xFF, 0x03, nameBytes.length, ...nameBytes]
      });

      if (!isTempoTrack) {
        // Program Change
        events.push({
          tick: 0,
          bytes: [0xC0 | (channel & 0x0F), gmProgram & 0x7F]
        });

        // Note On / Off events
        notes.forEach(n => {
          const startTick = Math.max(0, Math.round(n.startBeat * ppq));
          const endTick = Math.max(startTick + 1, Math.round((n.startBeat + n.durationBeats) * ppq));
          const vel = Math.max(1, Math.min(127, Math.round(n.velocity)));
          const midiNote = Math.max(0, Math.min(127, Math.round(n.midi)));

          events.push({ tick: startTick, bytes: [0x90 | (channel & 0x0F), midiNote, vel] });
          events.push({ tick: endTick, bytes: [0x80 | (channel & 0x0F), midiNote, 0] });
        });
      }

      // Sort by tick
      events.sort((a, b) => a.tick - b.tick);

      const trackData = [];
      let lastTick = 0;
      events.forEach(ev => {
        const delta = Math.max(0, ev.tick - lastTick);
        trackData.push(...writeVarLen(delta), ...ev.bytes);
        lastTick = ev.tick;
      });

      // End of Track
      trackData.push(0x00, 0xFF, 0x2F, 0x00);

      // MTrk header + length + data
      return [...stringToBytes('MTrk'), ...writeUInt32(trackData.length), ...trackData];
    }

    function downloadMidi(singleTrackId = null) {
      const ppq = 480;
      const tracksToExport = [];

      // Track 0: Tempo & Conductor Track
      tracksToExport.push(buildTrackChunk('ZIMMER_CONDUCTOR', 0, 0, [], ppq, true, APP_STATE.bpm));

      TRACK_DEFS.forEach(def => {
        if (singleTrackId && def.id !== singleTrackId) return;
        const notes = APP_STATE.tracks[def.id] || [];
        if (notes.length > 0) {
          tracksToExport.push(buildTrackChunk(def.name, def.channel, def.gmProgram, notes, ppq, false, APP_STATE.bpm));
        }
      });

      if (tracksToExport.length <= 1) {
        logMsg('No notes available to export! Enable at least one track.', 'warn');
        return;
      }

      // SMF Format 1 Header: MThd, length=6, format=1, numTracks, ppq
      const header = [
        ...stringToBytes('MThd'),
        ...writeUInt32(6),
        ...writeUInt16(1),
        ...writeUInt16(tracksToExport.length),
        ...writeUInt16(ppq)
      ];

      const fullBytes = new Uint8Array([...header, ...tracksToExport.flat()]);
      const blob = new Blob([fullBytes], { type: 'audio/midi' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      const suffix = singleTrackId ? singleTrackId.toUpperCase() : 'FULL_SCORE';
      const filename = `ZIMMER_${APP_STATE.preset.toUpperCase()}_${APP_STATE.key}_${APP_STATE.bpm}BPM_${suffix}.mid`;
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);

      logMsg(`Exported binary SMF-1 file: ${filename} (${fullBytes.length} bytes)`, 'info');
    }

    /**
     * =========================================================================
     * 5. WEB AUDIO API CINEMATIC SYNTHESIZER ENGINE
     * =========================================================================
     */
    function initAudio() {
      if (!APP_STATE.audioCtx) {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        APP_STATE.audioCtx = new AudioCtx();

        APP_STATE.masterGain = APP_STATE.audioCtx.createGain();
        APP_STATE.masterGain.gain.value = 0.65;

        APP_STATE.analyser = APP_STATE.audioCtx.createAnalyser();
        APP_STATE.analyser.fftSize = 1024;

        // Simple algorithmic convolution reverb for giant cinema hall feel
        const reverbLen = APP_STATE.audioCtx.sampleRate * 2.4;
        const impulse = APP_STATE.audioCtx.createBuffer(2, reverbLen, APP_STATE.audioCtx.sampleRate);
        for (let ch = 0; ch < 2; ch++) {
          const data = impulse.getChannelData(ch);
          for (let i = 0; i < reverbLen; i++) {
            data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / reverbLen, 2.2);
          }
        }
        APP_STATE.reverbNode = APP_STATE.audioCtx.createConvolver();
        APP_STATE.reverbNode.buffer = impulse;

        const reverbGain = APP_STATE.audioCtx.createGain();
        reverbGain.gain.value = 0.32;

        APP_STATE.masterGain.connect(APP_STATE.analyser);
        APP_STATE.masterGain.connect(APP_STATE.reverbNode);
        APP_STATE.reverbNode.connect(reverbGain);
        reverbGain.connect(APP_STATE.analyser);
        APP_STATE.analyser.connect(APP_STATE.audioCtx.destination);
      }
      if (APP_STATE.audioCtx.state === 'suspended') {
        APP_STATE.audioCtx.resume();
      }
    }

    function scheduleNoteAudio(trackId, note, startTime, secPerBeat) {
      const ctx = APP_STATE.audioCtx;
      const freq = midiToFreq(note.midi);
      const dur = Math.max(0.08, note.durationBeats * secPerBeat);
      const vel = note.velocity / 127;

      const osc1 = ctx.createOscillator();
      const osc2 = ctx.createOscillator();
      const filter = ctx.createBiquadFilter();
      const gain = ctx.createGain();

      let useOsc2 = false;

      if (trackId === 'sub') {
        osc1.type = 'sine';
        osc1.frequency.setValueAtTime(freq, startTime);
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(140, startTime);
        gain.gain.setValueAtTime(0.0001, startTime);
        gain.gain.linearRampToValueAtTime(0.32 * vel, startTime + 0.12);
        gain.gain.exponentialRampToValueAtTime(0.0001, startTime + dur + 0.15);
      } else if (trackId === 'braaam') {
        osc1.type = 'sawtooth';
        osc2.type = 'sawtooth';
        osc1.frequency.setValueAtTime(freq, startTime);
        osc2.frequency.setValueAtTime(freq * 1.007, startTime); // CS-80 detune
        useOsc2 = true;
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(120, startTime);
        filter.frequency.exponentialRampToValueAtTime(1400, startTime + Math.min(0.45, dur * 0.35));
        filter.frequency.exponentialRampToValueAtTime(220, startTime + dur);
        gain.gain.setValueAtTime(0.0001, startTime);
        gain.gain.linearRampToValueAtTime(0.22 * vel, startTime + 0.18);
        gain.gain.exponentialRampToValueAtTime(0.0001, startTime + dur + 0.2);
      } else if (trackId === 'arp') {
        osc1.type = 'triangle';
        osc1.frequency.setValueAtTime(freq, startTime);
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(1800, startTime);
        gain.gain.setValueAtTime(0.0001, startTime);
        gain.gain.linearRampToValueAtTime(0.11 * vel, startTime + 0.015);
        gain.gain.exponentialRampToValueAtTime(0.0001, startTime + dur);
      } else if (trackId === 'pad') {
        osc1.type = 'sawtooth';
        osc2.type = 'triangle';
        osc1.frequency.setValueAtTime(freq, startTime);
        osc2.frequency.setValueAtTime(freq * 0.996, startTime);
        useOsc2 = true;
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(620, startTime);
        gain.gain.setValueAtTime(0.0001, startTime);
        gain.gain.linearRampToValueAtTime(0.065 * vel, startTime + 0.45);
        gain.gain.linearRampToValueAtTime(0.05 * vel, startTime + Math.max(0.5, dur - 0.3));
        gain.gain.exponentialRampToValueAtTime(0.0001, startTime + dur + 0.3);
      } else if (trackId === 'lead') {
        osc1.type = 'sawtooth';
        osc1.frequency.setValueAtTime(freq, startTime);
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(2400, startTime);
        gain.gain.setValueAtTime(0.0001, startTime);
        gain.gain.linearRampToValueAtTime(0.12 * vel, startTime + 0.08);
        gain.gain.exponentialRampToValueAtTime(0.0001, startTime + dur + 0.2);
      } else if (trackId === 'timp') {
        osc1.type = 'sine';
        osc1.frequency.setValueAtTime(freq * 1.9, startTime);
        osc1.frequency.exponentialRampToValueAtTime(freq * 0.7, startTime + 0.22);
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(300, startTime);
        gain.gain.setValueAtTime(0.0001, startTime);
        gain.gain.linearRampToValueAtTime(0.35 * vel, startTime + 0.01);
        gain.gain.exponentialRampToValueAtTime(0.0001, startTime + 0.55);
      }

      osc1.connect(filter);
      if (useOsc2) osc2.connect(filter);
      filter.connect(gain);
      gain.connect(APP_STATE.masterGain);

      osc1.start(startTime);
      osc1.stop(startTime + dur + 0.6);
      APP_STATE.scheduledNodes.push(osc1);
      if (useOsc2) {
        osc2.start(startTime);
        osc2.stop(startTime + dur + 0.6);
        APP_STATE.scheduledNodes.push(osc2);
      }
    }

    function startPlayback() {
      stopPlayback();
      initAudio();

      const ctx = APP_STATE.audioCtx;
      const secPerBeat = 60 / APP_STATE.bpm;
      APP_STATE.startTimeAudio = ctx.currentTime + 0.08;
      APP_STATE.isPlaying = true;
      setStatus('PLAYING');
      logMsg(`Audio engine online. Playing ${APP_STATE.bars} bars @ ${APP_STATE.bpm} BPM...`, 'info');

      TRACK_DEFS.forEach(def => {
        if (!def.enabled) return;
        const notes = APP_STATE.tracks[def.id] || [];
        notes.forEach(n => {
          scheduleNoteAudio(def.id, n, APP_STATE.startTimeAudio + n.startBeat * secPerBeat, secPerBeat);
        });
      });

      const totalBeats = APP_STATE.bars * 4;
      function updateLoop() {
        if (!APP_STATE.isPlaying) return;
        const elapsed = Math.max(0, ctx.currentTime - APP_STATE.startTimeAudio);
        APP_STATE.playheadBeat = elapsed / secPerBeat;

        const currentBar = Math.min(APP_STATE.bars, Math.floor(APP_STATE.playheadBeat / 4) + 1);
        document.getElementById('stepReadout').textContent =
          `BAR ${String(currentBar).padStart(2, '0')} / ${String(APP_STATE.bars).padStart(2, '0')}`;

        drawPianoRoll();
        drawOscilloscope();

        if (APP_STATE.playheadBeat >= totalBeats + 0.5) {
          stopPlayback();
          logMsg('Playback sequence complete.');
          return;
        }
        APP_STATE.rafId = requestAnimationFrame(updateLoop);
      }
      updateLoop();
    }

    function stopPlayback() {
      APP_STATE.isPlaying = false;
      APP_STATE.playheadBeat = 0;
      if (APP_STATE.rafId) cancelAnimationFrame(APP_STATE.rafId);
      APP_STATE.scheduledNodes.forEach(node => {
        try { node.stop(); } catch (e) {}
      });
      APP_STATE.scheduledNodes = [];
      setStatus('READY');
      document.getElementById('stepReadout').textContent =
        `BAR 01 / ${String(APP_STATE.bars).padStart(2, '0')}`;
      drawPianoRoll();
      drawIdleOscilloscope();
    }

    /**
     * =========================================================================
     * 6. VISUALIZERS (OSCILLOSCOPE & PIANO ROLL)
     * =========================================================================
     */
    const scopeCanvas = document.getElementById('scopeCanvas');
    const pianoCanvas = document.getElementById('pianoRollCanvas');

    function resizeCanvases() {
      [scopeCanvas, pianoCanvas].forEach(c => {
        const rect = c.getBoundingClientRect();
        c.width = Math.max(300, Math.floor(rect.width));
        c.height = Math.max(120, Math.floor(rect.height));
      });
      drawPianoRoll();
      if (!APP_STATE.isPlaying) drawIdleOscilloscope();
    }

    function drawIdleOscilloscope() {
      const ctx = scopeCanvas.getContext('2d');
      const w = scopeCanvas.width;
      const h = scopeCanvas.height;
      ctx.fillStyle = '#020703';
      ctx.fillRect(0, 0, w, h);

      ctx.strokeStyle = 'rgba(0, 255, 65, 0.14)';
      ctx.lineWidth = 1;
      for (let x = 0; x < w; x += 40) {
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
      }
      ctx.beginPath();
      ctx.moveTo(0, h / 2);
      ctx.lineTo(w, h / 2);
      ctx.strokeStyle = 'rgba(0, 255, 65, 0.55)';
      ctx.stroke();
    }

    function drawOscilloscope() {
      if (!APP_STATE.analyser) return;
      const ctx = scopeCanvas.getContext('2d');
      const w = scopeCanvas.width;
      const h = scopeCanvas.height;
      const analyser = APP_STATE.analyser;
      const bufferLength = analyser.frequencyBinCount;
      const dataArray = new Uint8Array(bufferLength);
      analyser.getByteTimeDomainData(dataArray);

      ctx.fillStyle = 'rgba(2, 7, 3, 0.45)';
      ctx.fillRect(0, 0, w, h);

      ctx.lineWidth = 2;
      ctx.strokeStyle = '#00ff41';
      ctx.shadowBlur = 8;
      ctx.shadowColor = '#00ff41';
      ctx.beginPath();

      const sliceWidth = w / bufferLength;
      let x = 0;
      for (let i = 0; i < bufferLength; i++) {
        const v = dataArray[i] / 128.0;
        const y = (v * h) / 2;
        if (i === 0) ctx.moveTo(x, y);
        else ctx.lineTo(x, y);
        x += sliceWidth;
      }
      ctx.lineTo(w, h / 2);
      ctx.stroke();
      ctx.shadowBlur = 0;
    }

    function drawPianoRoll() {
      const ctx = pianoCanvas.getContext('2d');
      const w = pianoCanvas.width;
      const h = pianoCanvas.height;
      const totalBeats = APP_STATE.bars * 4;
      const minMidi = 24;
      const maxMidi = 96;
      const midiRange = maxMidi - minMidi;

      ctx.fillStyle = '#020703';
      ctx.fillRect(0, 0, w, h);

      // Bar grid lines
      for (let b = 0; b <= totalBeats; b++) {
        const x = (b / totalBeats) * w;
        const isBar = b % 4 === 0;
        ctx.strokeStyle = isBar ? 'rgba(0, 255, 65, 0.28)' : 'rgba(0, 255, 65, 0.08)';
        ctx.lineWidth = isBar ? 1 : 0.5;
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, h);
        ctx.stroke();
        if (isBar && b < totalBeats) {
          ctx.fillStyle = 'rgba(0, 255, 65, 0.55)';
          ctx.font = '10px Fira Code, monospace';
          ctx.fillText(`B${b / 4 + 1}`, x + 3, 12);
        }
      }

      // Draw notes per track
      TRACK_DEFS.forEach(def => {
        if (!def.enabled) return;
        const notes = APP_STATE.tracks[def.id] || [];
        ctx.fillStyle = def.color;
        ctx.shadowColor = def.color;
        ctx.shadowBlur = 5;

        notes.forEach(n => {
          const x = (n.startBeat / totalBeats) * w;
          const nw = Math.max(2, (n.durationBeats / totalBeats) * w - 1);
          const normY = 1 - (n.midi - minMidi) / midiRange;
          const y = Math.max(0, Math.min(h - 5, normY * h));
          const nh = Math.max(3, Math.floor(h / 45));
          ctx.fillRect(x, y, nw, nh);
        });
      });
      ctx.shadowBlur = 0;

      // Playhead line
      if (APP_STATE.isPlaying) {
        const px = (APP_STATE.playheadBeat / totalBeats) * w;
        ctx.strokeStyle = '#00f3ff';
        ctx.lineWidth = 2;
        ctx.shadowColor = '#00f3ff';
        ctx.shadowBlur = 10;
        ctx.beginPath();
        ctx.moveTo(px, 0);
        ctx.lineTo(px, h);
        ctx.stroke();
        ctx.shadowBlur = 0;
      }
    }

    /**
     * =========================================================================
     * 7. RANDOMIZE & PRESET CONTROLLERS
     * =========================================================================
     */
    function applyPreset(presetKey) {
      if (presetKey === 'random') {
        randomizeAll();
        return;
      }
      const p = PRESETS[presetKey];
      if (!p) return;

      APP_STATE.preset = presetKey;
      APP_STATE.key = p.key;
      APP_STATE.scale = p.scale;
      APP_STATE.bpm = p.bpm;
      APP_STATE.bars = p.bars;
      APP_STATE.intensity = p.intensity;
      APP_STATE.chordProgression = [...p.prog];

      TRACK_DEFS.forEach(def => {
        def.enabled = !!p.tracks[def.id];
      });

      syncUIControls();
      logMsg(`Loaded preset protocol: ${p.label}`, 'info');
      generateSequence();
    }

    function randomizeAll() {
      const scaleKeys = Object.keys(SCALES);
      APP_STATE.preset = 'random';
      APP_STATE.key = NOTE_NAMES[Math.floor(Math.random() * NOTE_NAMES.length)];
      APP_STATE.scale = scaleKeys[Math.floor(Math.random() * scaleKeys.length)];
      APP_STATE.bpm = 58 + Math.floor(Math.random() * 58);
      APP_STATE.intensity = 45 + Math.floor(Math.random() * 55);

      const progOptions = [
        [0, 5, 3, 4],
        [0, 6, 5, 4],
        [0, 1, 0, 6],
        [0, 3, 5, 6],
        [0, 4, 5, 3]
      ];
      APP_STATE.chordProgression = progOptions[Math.floor(Math.random() * progOptions.length)];

      TRACK_DEFS.forEach(def => {
        def.enabled = Math.random() > 0.2;
      });
      // Guarantee at least sub or pad
      TRACK_DEFS[0].enabled = true;

      syncUIControls();
      logMsg('INITIATING RANDOMIZE SEQUENCE...', 'warn');
      logMsg(`Synthesizing harmonic matrix: ${APP_STATE.key} ${SCALES[APP_STATE.scale].name} @ ${APP_STATE.bpm} BPM`, 'info');
      generateSequence();
    }

    function syncUIControls() {
      document.getElementById('keySelect').value = APP_STATE.key;
      document.getElementById('scaleSelect').value = APP_STATE.scale;
      document.getElementById('bpmSlider').value = APP_STATE.bpm;
      document.getElementById('bpmValue').textContent = `${APP_STATE.bpm} BPM`;
      document.getElementById('barsSelect').value = APP_STATE.bars;
      document.getElementById('intensitySlider').value = APP_STATE.intensity;
      document.getElementById('intensityValue').textContent = `${APP_STATE.intensity}%`;

      document.querySelectorAll('.preset-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.preset === APP_STATE.preset);
      });

      TRACK_DEFS.forEach(def => {
        const cb = document.getElementById(`track_${def.id}`);
        if (cb) cb.checked = def.enabled;
      });
    }

    function buildDynamicUI() {
      const toggleContainer = document.getElementById('trackToggles');
      const stemContainer = document.getElementById('stemDownloads');
      toggleContainer.innerHTML = '';
      stemContainer.innerHTML = '';

      TRACK_DEFS.forEach(def => {
        // Toggle checkbox
        const label = document.createElement('label');
        label.className = 'flex items-center justify-between px-2 py-1 bg-black/50 border border-green-500/30 rounded cursor-pointer hover:border-green-400';
        label.innerHTML = `
          <span class="flex items-center gap-2">
            <input type="checkbox" id="track_${def.id}" ${def.enabled ? 'checked' : ''} class="accent-green-400">
            <span style="color:${def.color}">${def.name}</span>
          </span>
          <span class="text-[10px] opacity-60">CH${def.channel + 1}</span>
        `;
        label.querySelector('input').addEventListener('change', (e) => {
          def.enabled = e.target.checked;
          generateSequence();
        });
        toggleContainer.appendChild(label);

        // Stem download button
        const stemBtn = document.createElement('button');
        stemBtn.className = 'hacker-btn px-2 py-1.5 rounded text-[10px] truncate';
        stemBtn.textContent = `⬇ ${def.id.toUpperCase()}.MID`;
        stemBtn.addEventListener('click', () => downloadMidi(def.id));
        stemContainer.appendChild(stemBtn);
      });
    }

    /**
     * =========================================================================
     * 8. EVENT LISTENERS & BOOTSTRAP
     * =========================================================================
     */
    document.querySelectorAll('.preset-btn').forEach(btn => {
      btn.addEventListener('click', () => applyPreset(btn.dataset.preset));
    });

    document.getElementById('keySelect').addEventListener('change', (e) => {
      APP_STATE.key = e.target.value;
      generateSequence();
    });

    document.getElementById('scaleSelect').addEventListener('change', (e) => {
      APP_STATE.scale = e.target.value;
      generateSequence();
    });

    document.getElementById('bpmSlider').addEventListener('input', (e) => {
      APP_STATE.bpm = Number(e.target.value);
      document.getElementById('bpmValue').textContent = `${APP_STATE.bpm} BPM`;
    });

    document.getElementById('barsSelect').addEventListener('change', (e) => {
      APP_STATE.bars = Number(e.target.value);
      generateSequence();
    });

    document.getElementById('intensitySlider').addEventListener('input', (e) => {
      APP_STATE.intensity = Number(e.target.value);
      document.getElementById('intensityValue').textContent = `${APP_STATE.intensity}%`;
    });

    document.getElementById('intensitySlider').addEventListener('change', generateSequence);
    document.getElementById('randomizeBtn').addEventListener('click', randomizeAll);
    document.getElementById('generateBtn').addEventListener('click', generateSequence);
    document.getElementById('playBtn').addEventListener('click', startPlayback);
    document.getElementById('stopBtn').addEventListener('click', stopPlayback);
    document.getElementById('downloadFullBtn').addEventListener('click', () => downloadMidi(null));
    document.getElementById('clearLogBtn').addEventListener('click', () => {
      logEl.innerHTML = '';
      logMsg('Console buffer cleared.');
    });

    window.addEventListener('resize', resizeCanvases);

    // Boot sequence
    window.addEventListener('DOMContentLoaded', () => {
      buildDynamicUI();
      resizeCanvases();
      logMsg('Booting ZIMMER.SYS kernel v9.4...');
      logMsg('Loading SMF-1 binary MIDI encoder... OK');
      logMsg('Initializing Web Audio CS-80 brass/sub synth engine... OK');
      applyPreset('braaam');
    });
  </script>
</body>
</html>
