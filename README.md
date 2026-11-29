# Chi Circle

A one-file, touch-first game by **KoiFlame**. The gun at the bottom center fires straight up. You draw circles to set its rate, and you time fruit as they arc across that column. Open `index.html`. There is no build step.

On a phone, serve the folder so Safari can load it:

```bash
python3 -m http.server 47321
```

Then open `http://<your-computer>:47321/`. The page locks scrolling and pinch-zoom, sizes the canvas to the visual viewport (including the iPhone safe area), and draws at `devicePixelRatio` up to 3. A mouse drag is the same gesture as a finger.

## Controls

- **Draw circles** with one continuous touch. Each completed loop sets the gun's fire rate. The barrel only shoots vertically, up the center column. A faint dashed line marks that column.
- **The latest circle wins.** Rounds per minute equal that circle's score. A 100% circle is 100 RPM (a round every 0.6s). A 60% circle is 60 RPM. The number on screen is that rate, so it matches the "last circle" label instead of lagging behind an average. Consistency is already part of the circle score.
- **Stop drawing and the gun winds down.** The rate falls in a straight line from that circle's RPM to 0 over 4 seconds. The bar under the tier pips is the time left. Decay pauses while your stroke has already become a circle, so finishing the next loop doesn't get eaten. It also pauses during a Koi Flame burst.
- **Below 15 RPM the barrel stays quiet.** That is one round every 4 seconds, too slow to aim on purpose and mostly a way to nick a bomb by accident. A finished loop scores well above 15%, so the floor only cuts the tail of the decay, not a real circle.
- **Swipe** still slices. A straight, quick stroke cuts. Once the stroke turns into a loop it stops cutting, so charging the gun does not mow the board. A swipe does not change the fire rate.
- Bullets pop fruit. A bullet or a blade on a bomb costs a life. Fruit that falls off the bottom costs a life. A piece that leaves through the side does not. Bombs that drift off do not.
- You have 3 lives. On the still-water screen, tap to play again. The speaker button mutes the small synthesized tones.

## Circle score

A loop is scored only after it reads as one circle: about 290° of turning in a single direction, then a return close to where that loop started (or you lift while already nearly closed). The gap at the closest point has to be under about 0.62 × the radius. The radius has to sit between `max(32, 5.5% of the short screen side)` and 48% of that side. Straight swipes and figure-eights are not circles. Turning is measured on a smoothed copy of the stroke so finger jitter still counts. The score itself uses the real samples, with only a light smooth that does not move the first or last point, so a wobbly shape still costs you.

Fit a circle to the loop. Let `R` be the mean distance of the points from that center, `σ` the standard deviation of those distances, and `gap` the distance from the first point to the last.

**Roundness** — low radial variance:

```
roundness = clamp(1 - (σ / R) / 0.40, 0, 1)
```

**Closure** — the end of the loop meets the start:

```
closure = clamp(1 - (gap / R) / 0.85, 0, 1)
```

**Consistency** — steady speed, and similar to the previous circle.

Segment speed is distance / time along the stroke. `cv` is the coefficient of variation of those speeds. `V` is total path length / duration.

```
intra = clamp(1 - max(0, cv - 0.15) / 0.70, 0, 1)
```

The first circle uses `consistency = intra`, so one careful loop can still be Perfect. Later circles also have to match the previous accepted circle:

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

| Tier | Score | Gun |
| --- | --- | --- |
| Rough | under 60% | under 60 RPM |
| Clean | 60–84% | 60–84 RPM |
| Perfect | 85% and up | 85–100 RPM |

Perfect flashes the screen gold. Each loop also adds a few points: 15 for Perfect, 6 for Clean.

The three pips are the last three circles, so you can see a Perfect streak building. They do not average the fire rate.

## Koi Flame

Three Perfect circles in a row, with no Rough or Clean between them, start a 2.4 second burst at 180 RPM. Those rounds are flaming and a little wider. They still only travel up the column, and they still cost a life if they hit a bomb. The streak resets when the burst starts, so you build the next one from scratch. After the burst, the gun returns to the latest circle's RPM and the 4 second decay.

## Tests

Open `index.html?test=1` to run the gesture checks in the page. A careful loop should land Perfect and set that RPM, the rate should fall to zero in 4 seconds, bullets should travel straight up the center and pop fruit, a bomb on that line should cost a life, and three Perfect loops should start Koi Flame.
