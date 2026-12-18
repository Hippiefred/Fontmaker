ZIMMER.MID // SYNTHETIC ORCHESTRA MIDI GENERATOR

A single-file, 90s hacker-CRT browser utility for auditioning and exporting multi-track cinematic orchestra MIDI scores built around synthesizer textures, ostinatos, and algorithmic randomization.

zimmer_midi_generator.html combines a pure JavaScript Standard MIDI File (SMF Format 1) binary encoder, a Web Audio API synth/percussion preview engine, a real-time oscilloscope, and a glowing piano roll inside one standalone HTML document.

Features
Film-Score Presets & Randomization: One-click archetypes including BRAAAM (INCEPTION), TIME (INTERSTELLAR), DUNE (SPICE), BLADE RUNNER 2049, plus RANDOM OVERRIDE for procedural variations.
Transport & Score Controls: Adjust tempo (BPM), root key, scale/mode, bar count, seed/randomness behavior, and active stems before exporting.
Web Audio API Preview: Audition detuned sawtooth brass swells, sub-bass drones, pulsing arpeggios, shimmering pads, lead motifs, and timpani hits routed through an algorithmic hall reverb.
Multi-Track & Stem MIDI Export: Encode and download either a combined multi-track .mid score or individual stem .mid files directly in the browser with no backend.
CRT Visualizers: Live canvas oscilloscope/spectrum readout paired with a scrolling piano roll and playhead.
90s Hacker Aesthetic: Phosphor-green and cyan scanline UI, monospace typography, and terminal-style status readouts.
Quick Start

No build step, package manager, or server is required.

Download or clone zimmer_midi_generator.html.
Double-click it to open in any modern desktop browser (Chrome, Firefox, Edge, Safari).
Click PLAY PREVIEW to unlock Web Audio and audition a patch.
Tweak presets or hit RANDOM OVERRIDE, then click EXPORT FULL .MID (or a stem export button).
DAW & Sampler Workflow

Because the exporter outputs standard SMF Format 1 tracks, the downloaded .mid files are meant to drive your own instruments rather than bake audio:

Import the .mid file into Ableton Live, FL Studio, Logic Pro, Cubase, or Reaper.
Assign each track to your preferred library (e.g., Spitfire, Native Instruments, u-he Zebra, Serum, Omnisphere).
Layer low brass, sub-bass, and percussion stems, then automate filter cutoff and reverb sends to taste.
