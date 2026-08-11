# Holographic Flicker Glass Effect

A futuristic glassmorphism UI component featuring a subtle holographic flicker, animated light sweep, translucent glass surface, and responsive interactions.

Built entirely with **HTML and Vanilla CSS** — no JavaScript or external libraries required.

## ✨ Features

* 🪟 Glassmorphism surface with backdrop blur
* 🌈 Animated holographic gradient
* ⚡ Subtle flicker animation
* ✨ Moving holographic light sweep
* 💫 Soft glow and depth effects
* 🎨 Dark futuristic visual style
* 🖱️ Interactive hover effects
* ⌨️ Keyboard-accessible button focus state
* ♿ Reduced-motion support
* 📱 Responsive on mobile and desktop
* 🚀 Hardware-accelerated animations
* 📦 No external dependencies

## 📁 Files

```text
holographic-flicker/
├── index.html
├── style.css
└── README.md
```

## 🚀 Usage

Include the stylesheet in your HTML:

```html
<link rel="stylesheet" href="style.css">
```

Then use the component markup:

```html
<article class="holo-card">
  <div class="holo-glow" aria-hidden="true"></div>

  <div class="holo-noise" aria-hidden="true"></div>

  <div class="holo-content">
    <span class="holo-badge">
      SYSTEM ONLINE
    </span>

    <h2>Holographic Interface</h2>

    <p>
      Experience a translucent glass surface enhanced
      with animated holographic reflections and flicker.
    </p>

    <div class="holo-status">
      <span class="status-dot" aria-hidden="true"></span>
      <span>Secure connection established</span>
    </div>

    <button class="holo-button" type="button">
      Explore Effect
    </button>
  </div>
</article>
```

## 🎨 Customization

The primary colors and component properties are controlled through CSS custom properties:

```css
:root {
  --holo-bg: #07111f;
  --holo-surface: rgba(255, 255, 255, 0.08);
  --holo-border: rgba(255, 255, 255, 0.18);

  --holo-cyan: #54f5ff;
  --holo-blue: #658cff;
  --holo-pink: #ff65c7;
  --holo-purple: #a96cff;

  --holo-radius: 24px;
}
```

You can modify these values to create different holographic color schemes.

## ⚙️ Animations

The effect uses several pure CSS animations:

### Holographic Rotation

Rotates the background glow continuously to create a dynamic holographic appearance.

### Holographic Sweep

Moves a gradient across the glass surface to simulate reflected light.

### Holographic Flicker

Creates subtle variations in glow intensity for a futuristic flickering effect.

### Holographic Noise

Adds a lightweight animated scan-line texture to the surface.

### Status Pulse

Animates the status indicator to communicate an active state.

## ♿ Accessibility

The component includes accessibility considerations:

* Semantic HTML elements
* Descriptive heading structure
* Keyboard-focusable button
* Visible `:focus-visible` state
* Decorative layers marked with `aria-hidden`
* `prefers-reduced-motion` support

Users who prefer reduced motion will have animations substantially reduced.

## 📱 Responsive Design

The component adapts to smaller screens using CSS media queries.

The card:

* Reduces internal padding
* Adjusts border radius
* Maintains readable typography
* Remains fully usable on mobile devices

## 🌙 Dark Mode Compatibility

The component uses a dark glassmorphism visual foundation and translucent surfaces, making it suitable for dark interfaces.

The CSS custom properties can also be overridden when integrating the component into an existing light or dark theme.

## 🧩 Dependencies

None.

This component uses:

* HTML5
* CSS3
* CSS custom properties
* CSS gradients
* CSS animations
* Backdrop filtering

No JavaScript framework or external library is required.

## ⚡ Performance

The component is designed to keep animations lightweight by primarily animating:

* `transform`
* `opacity`
* GPU-friendly visual layers

Decorative animation layers also use `translateZ(0)` / `translate3d()` where appropriate for hardware-accelerated rendering.

## 🖥️ Browser Support

Modern browsers supporting:

* CSS `backdrop-filter`
* CSS gradients
* CSS animations
* CSS custom properties

Browsers without `backdrop-filter` support will still display the component using the translucent background and border styling.

## 📄 License

This component follows the license and contribution guidelines of the parent **EaseMotion-css** repository.

## 🤝 Contribution

Contributions and improvements are welcome.

Please follow the repository's contribution guidelines before submitting changes.
