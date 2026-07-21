# 🦦 Little Nose · Meerkat Birthday Greeting

An interactive birthday greeting page built with vanilla HTML, CSS, and JavaScript — featuring meerkats (狐獴).

## ✨ Features

- **Animated intro screen** — tap the meerkat's nose to reveal the celebration
- **Golden particle burst** — satisfying WebAudio chimes + canvas confetti on click
- **Animated carousel** — speech bubbles from each meerkat character, auto-advancing with smooth scroll-snap
- **Polaroid gallery** — rotated photo cards with hover effects
- **Handwritten letter** — styled in Chinese brush fonts from Google Fonts
- **Meerkat parade** — meerkats run across the bottom of the screen after the reveal
- **Bokeh background** — floating petals and golden orbs on the main page
- **Whack-a-mole mini-game** — "Meerkat Sentry": tap meerkats as they pop up, 30-second timer, escalating speed
- **Infinite heart button** — click to spawn flying emoji hearts with sound

## 🛠 Tech Stack

- Pure HTML / CSS / JavaScript (no frameworks, no build step)
- Canvas API — particle effects, bokeh, burst animation
- Web Audio API — procedural chime sounds, no audio files required
- CSS animations — scroll reveal, shimmer text, dancing meerkats
- Google Fonts — Ma Shan Zheng, Noto Serif SC, ZCOOL XiaoWei (Chinese brush fonts)
- IntersectionObserver — scroll-triggered reveal animations

## 📁 Structure

```
index.html          # Everything in one file
img/
  meerkat_cutout1.png
  meerkat_cutout2.png
  meerkat_cutout3.png
  net1.png
  net2y.png
  net3.png
  net4.webp
  net5.webp
```

## 🚀 Usage

Open `index.html` in any modern browser. No server required — works as a local file.

To personalize: replace the images in `img/` with photos of your own pets, update the text in `index.html` (character names, letter content, speech bubbles).

## 📱 Mobile-friendly

Responsive design with `svh` units, safe-area-inset support for notched phones, touch events, and a fullscreen intro on narrow viewports.

---

*Built as a personal gift project. The Chinese text reads as a birthday letter from pet meerkats to their owner.*
