CoypuJS plays sound through **[superdough](https://www.npmjs.com/package/superdough) 1.4.0**, Strudel's Dirt-style sampler/synth engine on Web Audio.

## Wiring
- `src/audio/engine.js` – only module importing superdough; `startAudio()` runs `initAudio()`, loads `github:tidalcycles/dirt-samples`, registers synths. Exports `engine = {now, trigger}`.
- `src/audio/dirt.js` – converts SuperDirt messages to superdough values (renames, drops, aliases).
- `src/audio/clock.js` – Web Audio lookahead clock.
- `src/runtime/performance.js` – `PerformerSuperDirt` sends events to the engine.
- `src/playground.js` / `src/embed.js` – set `runtime.audio = engine`; audio starts on a user gesture.

## Sounds
Sound names are free-form strings passed to superdough.

**Samples** – the `tidalcycles/dirt-samples` bank, fetched at runtime (e.g. `bd`, `sd`, `hh`, `cp`). Pick a variation with `bd:3`.

**Synths** (pitched with `note`):
`sine`/`sin`, `sawtooth`/`saw`, `square`/`sqr`, `triangle`/`tri`, `supersaw`, `pulse`, `user`, and noise: `white`, `pink`, `brown`, `crackle`.

**Aliases**: `kick`→`bd`, `snare`→`sd`, `clap`→`cp`, `hihat`→`hh`, `conga`→`tabla`, `acid`→`sawtooth`.
`nothing` or an empty string plays silence.

## Parameters (Sequencer selectors)
`gain:`, `pan:`, `speed:`, `pitch:` (semitones), `cutoff:`, `resonance:`, `bpf:`, `bpq:`, `room:`, `size:`, `delay:`, `delayTime:`, `delayFb:`, `rel:`/`hold:`, `orbit:` (auto-assigned 0–11), plus `dirt:` for arbitrary keys (e.g. `attack`, `lpf`, `crush`, `shape`) passed straight to superdough.


