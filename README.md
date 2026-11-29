# Chi Circle

A one-file, touch-first fruit-slicing game by **KoiFlame**. Open `index.html` in a browser. There is no build step.

On a phone, serve the folder so Safari can load it:

```bash
python3 -m http.server 47321
```

Then open `http://<your-computer>:47321/`. The page locks scrolling and pinch-zoom, sizes the canvas to the visual viewport (including the iPhone safe area), and draws at `devicePixelRatio` up to 3. Mouse drag works the same way as a finger.

## Controls

- **Swipe** through fruit to slice it. A straight, quick stroke cuts. Once the stroke turns into a loop, it stops cutting, so a charge circle will not keep slicing.
- **Draw circles** with one continuous touch. Each completed loop adds a charge, up to 3. A fourth loop replaces the oldest.
- **Lift, then flick** to throw. The circle's own tangent is a poor aim — you finish the loop wherever your finger happens to be — so the throw is a separate straight flick. While a charge is armed, that next stroke aims and releases; it does not slice. Draw another circle instead of flicking if you want to add a charge.
- While you are drawing, a line from the ninja shows throw power (its length) and aim spread (the wedge). It points up until the flick, then it tracks the flick. The number at the tip is how many fruits the shuriken will pierce.
- Bombs cost a life if your blade touches them. A thrown shuriken, or the koi, clears a bomb safely. Fruit that falls off the bottom costs a life. A bomb that falls does not.
- You have 3 lives. On the still-water screen, tap to play again. The speaker button mutes the small synthesized tones.

## Circle score

A loop is scored only after it reads as one circle: about 290° of turning in a single direction, then a return close to where that loop started (or you lift while already nearly closed). The gap at the closest point has to be under about 0.62 × the radius. The radius has to sit between `max(32, 5.5% of the short screen side)` and 48% of that side. Straight swipes and figure-eights are not charges. Turning is measured on a smoothed copy of the stroke so finger jitter still counts as a loop. The score itself uses the real samples, with only a light smooth that does not move the first or last point, so a wobbly shape still costs you.

Fit a circle to the loop. Let `R` be the mean distance of the points from that center, `σ` the standard deviation of those distances, and `gap` the distance from the first point to the last.

**Roundness** — low radial variance:

```
roundness = clamp(1 - (σ / R) / 0.40, 0, 1)
```

**Closure** — the end of the loop meets the start:

```
closure = clamp(1 - (gap / R) / 0.85, 0, 1)
```

**Consistency** — steady speed, and similar to the previous circle in this charge.

Segment speed is distance / time along the stroke. `cv` is the coefficient of variation of those speeds. `V` is total path length / duration.

```
intra = clamp(1 - max(0, cv - 0.15) / 0.70, 0, 1)
```

The first circle in a charge uses `consistency = intra`, so a single careful loop can still be Perfect. Later circles also have to match the previous accepted circle:

```
radiusSim = clamp(1 - |R - R_prev| / R_prev / 0.50, 0, 1)
speedSim  = clamp(1 - |V - V_prev| / V_prev / 0.55, 0, 1)
match     = 0.55 * radiusSim + 0.45 * speedSim
consistency = 0.35 * intra + 0.65 * match
```

**Score**

```
percent = round(100 * (0.46 * roundness + 0.28 * closure + 0.26 * consistency))
```

| Tier | Score |
| --- | --- |
| Rough | under 60% |
| Clean | 60–84% |
| Perfect | 85% and up |

Perfect flashes the screen gold and plays a short two-note chime. Each loop also adds a few points: 15 for Perfect, 6 for Clean.

## What a charge does

`q` is the average of the stacked scores, from 0 to 1. `n` is how many charges you are holding (1–3).

- **Aim spread** (radians, applied randomly at release): `lerp(0.55, 0.04, q) * lerp(1, 0.8, (n - 1) / 2)`
- **Speed**: `lerp(820, 1750, q) * (1 + 0.1 * (n - 1))` pixels per second
- **Pierce**: 1 for a Rough or Clean circle, 2 for a Perfect. They add up.
- **Preview length**: `lerp(78, 210, q) * (0.8 + 0.1 * n)` pixels

A charge **decays** if you go 3 seconds without completing another circle. The oldest charge drops, and the timer starts over if any remain. The bar under the pips is that timer. It pauses while the current stroke has already become a circle.

## Koi Flame

If the three charges you are holding are all Perfect, the next flick is not a shuriken. It is a flaming koi that pierces everything in its path, including bombs, and shakes the screen as it leaves the hand. Drawing a non-Perfect loop, or letting a charge decay, breaks the streak.

## Tests

Open `index.html?test=1` to run the gesture checks in the page. A careful loop should land Perfect, a looser one lower, a straight swipe should only slice, and three Perfect loops should arm Koi Flame.
