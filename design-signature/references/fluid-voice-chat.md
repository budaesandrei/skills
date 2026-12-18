# Fluid voice chat

Proper names: voice mode visualiser, two-speaker fluid, audio-reactive stage, in-thread voice.

Voice mode as a strip of liquid above the transcript. Each speaker owns one side and one colour (warm for you, cool for the assistant). When someone talks, their colour is pushed in from their edge with a force set by their loudness: word onsets kick it, syllables ripple it, pauses let it sag. The two colours meet and curl in the middle. Under the stage, a large caption shows who is speaking and the current word in white, with the words already said in grey. When a turn ends, the caption fades down and the turn lands in the transcript, with any card it produced (weather, a day plan with changed times highlighted, a train ticket). The pointer can stir the liquid; typing works too.

- **Why it works:** a voice conversation has no visible shape, so the stage gives it one: you can see whose turn it is, how hard they are talking and when the other side takes over, at a glance and without reading. It keeps the effect around the conversation, never on the words, so the transcript stays plain and readable.
- **Origin:** designed for this catalogue.
- **Demo:** [../demos/fluid-voice-chat.html](../demos/fluid-voice-chat.html). No microphone is used: Play runs a scripted conversation, and a toggle can speak the assistant's lines with the browser's speech synthesis.

**Easy to get wrong:** driving the fluid from raw audio amplitude makes it flicker with every consonant. Drive it from an envelope with a fast attack and a slow release, and kick it on word onsets.

## Use when

- An assistant with a real voice mode, shown inside the same thread as text.
- Two parties whose turns matter: a person and an assistant, or two people with an interpreter.
- An empty or listening state that should feel alive without a spinner.

## Avoid when

- There is no voice at all: as a decoration behind text chat it is just a lava lamp.
- Devices without WebGL 2 and float render targets are the main audience; the demo falls back to a static two-colour gradient.
- The stage would sit behind the transcript text. Keep it in its own band.

## How it works

**Fluid.** A standard grid fluid in WebGL 2 (half-float render targets): splat forces and dye, curl, vorticity confinement, divergence, pressure by Jacobi iterations, projection, then advection of velocity and dye. Two dye channels hold the two speakers. The display pass maps each channel through `1 - exp(-2.2 x dye)` to its colour, adds a light shading from the dye gradient, a faint 22 px dot grid underneath, a soft edge vignette and one level of noise against banding.

**Speakers.** Each has an envelope:

```
kick     decays at 5 per second; set to 1 on each word, 0 after punctuation
syllable = 0.55 + 0.45 |sin(13.5 T + seed)| x (0.7 + 0.3 sin(3.1 T + seed))
target   = talking ? min(1, (0.25 + 0.75 kick) x syllable) : 0
env      eases to target at 22 per second rising, 7 falling
```

While `env > 0.01`, a splat enters at 2% from that speaker's edge, wandering up and down with slow sines, pushing inwards with force `(0.5 + 1.9 env)` grid widths per second, dye `0.42 env`, and radius `0.0022 + 0.0035 env`. A level meter beside each name shows the same envelope. In a real product, feed the envelope from the microphone and the TTS output instead of the script.

**Pointer.** Moves add a small velocity splat (radius 0.0012) with a trace of both dyes, smoothed by half the distance each frame.

**Captions and transcript.** Words advance at `150 ms + 30 ms per letter`, plus 220 ms after a comma and 420 ms after a sentence. Stopping (the Stop button or Escape) cancels every pending wait, keeps the words said so far and marks the turn "(interrupted)". Turns drop into the transcript with a short arrival animation; typed turns are labelled "typed".

| Setting | Value | Why |
|---|---|---|
| Vorticity | 18 | Curls where the colours meet |
| Velocity / dye dissipation | 0.5 / 0.62 per second | Turns fade in a few seconds |
| Pressure carry-over | 0.8 | Faster convergence between frames |
| Quality levels | sim 112 / 88 / 72 / 56 cells; dye 400 / 300 / 240 / 180; Jacobi 18 / 12 / 9 / 6; pixel ratio 1.5 / 1.25 / 1 / 0.75 | Steps down under load |
| Stage height | `clamp(200px, 36vh, 420px)`; phones `clamp(160px, 27vh, 260px)` | Leaves room for caption and transcript |
| Idle stop | 7 s after the last speech or stir | Settled water costs nothing |

## Performance and practical limits

Measured at 4x CPU slowdown in Chromium at 1280 and 1920 wide: median 16.7 ms, 95th percentile about 16.8 ms. From the code:

- The simulation runs on a small grid (112 cells on the short side at best) and only the dye is at higher resolution; the canvas pixel ratio is capped at 1.5.
- **Adaptive quality:** in each window of 60 frames, more than 8 frames over 21 ms drops one level for good, carrying the current velocity and dye across.
- The loop stops when the stage is off screen (IntersectionObserver), when the tab is hidden, and 7 s after everything goes quiet.
- Meters move with `transform: scaleX`; captions change one text node per word.

Untested: Safari, Firefox, phones, high-DPI screens, real screen readers, and real microphone input.

## Accessibility

- The stage is `role="img"` with a label explaining which side is whom; the live caption is `aria-hidden` because it changes word by word.
- The transcript is the accessible record: each turn is an `article` with a hidden "You said:" / "Oriel said:" heading, and one polite live region announces each finished reply once.
- Stop and Escape work at any time; Jump to latest appears when scrolled up.
- Reduced motion: the fluid is stepped 70 times and drawn once as a still picture; pointer stirring is off; captions show the full sentence at once; speech is not started.
- Who is speaking is shown by name and state text ("hearing you", "Oriel is speaking"), not by colour alone.

## Requirements

- WebGL 2 with half-float colour buffers, and a static fallback.
- Real loudness envelopes from both audio streams, with the attack and release above.
- A full transcript beside the voice, and a typing path.
