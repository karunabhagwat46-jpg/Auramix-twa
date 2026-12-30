# Product Intelligence: AuraMix

**Researched:** 2026-12-29 · **Refresh:** 30d · **Scope:** Offline-First DSP Music PWA · **Confidence:** High

AuraMix is a mobile-first, offline-ready music player PWA combining studio-grade Web Audio DSP, 60fps reactive visualization, mood-based dual-deck automix, AI voice control, and motion-sensor DJ gestures in an obsidian-and-gold interface.

---

## 1. Your product and industry
- **Product:** Offline-first PWA music player with 5-band OReality EQ, ConvolverNode reverb, dual-deck crossfading, 60fps canvas visualizer, voice assistant, and Bubblewrap TWA APK packaging.
- **Industry:** Mobile Audio & DJ-Hybrid Music Players (PWA / Android TWA).

## 2. Top competitors
| Competitor | Core Expectation | Wedge / Gap |
| --- | --- | --- |
| Poweramp | `Table stakes` Parametric EQ, reverb, Hi-Res local playback | `Wedge` Zero-install PWA + Bubblewrap TWA with 60fps aura visualizer & voice control |
| Algoriddim djay | `Table stakes` Dual-deck automix & custom transition duration | `Wedge` Mood-tagged auto-crossfade + motion-sensor roll/pitch DJ gestures |
| Spotify / Web Players | `Table stakes` Fast search, playlists, offline caching | `Wedge` Local Web Audio AnalyserNode (no API 403 limits) + full offline IndexedDB |

## 3. How it works and key differentiator
- **Core flow:** Users import local audio or play cached tracks through Deck A/B, shape sound via OReality 5-band EQ and Hall Reverb, visualize live FFT 2048 at 60fps, or trigger hands-free voice and tilt-gesture controls.
- **Key differentiator:** Unifies audiophile DSP, dual-deck mood automix, and real-time 60fps reactive visuals inside an offline-ready PWA/TWA without streaming API lock-in.

## 4. Target users & key needs
- **Primary users:** Audiophiles, mobile commuters, and casual party/focus listeners playing local & offline libraries.
- **Key needs:** Instant offline playback, zero-clipping DSP/limiter clarity, smooth equal-power transitions, and clutter-free one-handed mobile controls.

## 5. Current market trends
- **Category shift:** Browser API restrictions on streaming visualizers have pushed listeners toward local Web Audio routing and offline-first PWAs with native Android TWA packaging.
