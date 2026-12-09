# Make a Wish

A generative visual animation in Python (`NumPy` + `Pygame`) featuring a two-tier cake on a stand with nine striped candles, a night sky background with vignette and beam sprites, animated gold lettering (`LetterLine`), and vectorized particle systems (`Motes`, `Sparks`, `Gather`, `WindFX`, `Smoke`, `Confetti`, and `Fireworks`).

## How It Works

### 1. Sprites, Backdrop & Procedural Cake (`build_background`, `build_vignette`, `build_cake`, `make_candle`)
- Builds a dark blue gradient background with subtle stars (`build_background`), a radial vignette (`build_vignette`), a soft light beam (`make_beam`), and cached additive light/spark sprites (`Glow`, `SparkBank`).
- Draws a two-tier cake (`build_cake`) at `2x` resolution (`560x520` logical cake surface) with cylindrical shading (`shade`), a stand/plate, a navy/gold ribbon with dots, gold flakes, pearl swags and borders, rosettes, frosting drips, and candle contact shadows, then smooth-scales it for anti-aliasing.
- Renders three striped candle styles (`make_candle`) at `3x` oversampling with wicks and shading.

### 2. Gold Typography (`gold_gradient`, `LetterLine`)
- Applies a vertical gold gradient (`gold_gradient`) across rendered serif glyphs (`make_font`, `render_spaced`).
- `LetterLine` animates letters sequentially (`stagger`) with cubic ease-out vertical motion, scale overshoot (`ease_out_back`), opacity fade-in, and optional sine-wave oscillation.

### 3. Vectorized Particle Systems (`Motes`, `Sparks`, `Gather`, `WindFX`, `Smoke`, `Confetti`, `Fireworks`)
- **`Motes`:** Ambient drifting and twinkling golden dust across the `800x1200` canvas.
- **`Sparks`:** Drag, gravity, lifetime, size, and color-indexed additive sparks for bursts and effects.
- **`Gather`:** Swirling golden particles converging toward target coordinates around the candles.
- **`WindFX`:** Multi-dot streaks moving toward the candle area when wind is active.
- **`Smoke`:** Pre-rendered alpha-blended puff sizes (`make_puff`) curling upward with wind drift from extinguished wicks.
- **`Confetti`:** Tumbling, spinning, and flipping rectangular confetti pieces in a warm/metallic palette.
- **`Fireworks`:** Launches rockets (`peony`, `ring`, `willow`) that burst into colored sparks and flashes over a fading trail layer (`self.layer` / `self.full`).

## Requirements

- Python 3.x
- `numpy`
- `pygame`

pip install numpy pygame

## Usage

python3 Wish.py

## Aperçu

![Aperçu 1](Imgs/preview-1.png)
![Aperçu 2](Imgs/preview-2.png)
![Aperçu 3](Imgs/preview-3.png)
![Aperçu 4](Imgs/preview-4.png)
