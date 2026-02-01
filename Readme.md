# Scroll Animations Using Pure CSS

A modern, experimental landing page demonstrating **scroll-driven animations using only CSS** - no JavaScript, no libraries, no hacks.

This project explores the **CSS Scroll-Driven Animations API** (`animation-timeline: view()`) to trigger smooth, performant animations as elements enter the viewport.

- 👉 **Live Demo:** [https://dileep-kumawat.github.io/Scroll-Animation-using-css/](https://dileep-kumawat.github.io/Scroll-Animation-using-css/)
- 👉 **Source Code:** [https://github.com/Dileep-kumawat/Scroll-Animation-using-css](https://github.com/Dileep-kumawat/Scroll-Animation-using-css)

---

## Why This Project Exists

Most “scroll animation” projects rely on:

* JavaScript observers
* Heavy animation libraries
* Performance-killing scroll listeners

This project deliberately avoids all of that.

**Goal:**
Prove that modern CSS alone is now powerful enough to handle scroll-based animations cleanly and efficiently.

If you’re still using JS for basic scroll reveals in 2025, you’re behind.

---

## Core Concepts Demonstrated

### 1. Scroll-Driven Animations (No JavaScript)

Uses the **CSS View Timeline API**:

```css
animation-timeline: view();
animation-range: entry 10% cover 70vh;
```

Animations are triggered naturally as elements enter the viewport — handled by the browser, not JavaScript.

---

### 2. Animation Patterns Used

* **Fade & Slide Up**
* **Scale-in Reveal**
* **Grow from Center**
* **Staggered Section Entry**
* **Hover Enhancements layered on scroll animations**

All animations are:

* GPU-friendly
* Declarative
* Easy to tweak

---

### 3. Key Animations

```css
@keyframes comeUp {
    from {
        opacity: 0;
        transform: translateY(100%) scale(0.5);
    }
    to {
        opacity: 1;
        transform: none;
    }
}

@keyframes growCenter {
    from {
        opacity: 0;
        scale: 0;
    }
    to {
        opacity: 1;
        scale: 1;
    }
}
```

These are reused across sections for consistency instead of random one-off animations (most people get this wrong).

---

## Sections Animated on Scroll

* Hero content entrance
* Stats grid reveal
* Card-based sections
* Split image/text layouts
* Image hover + scroll combos
* Quotes and typography reveals

Every major section reacts to scroll - **without a single line of JS**.

---

## Tech Stack

* **HTML5**
* **CSS3**

  * Scroll-Driven Animations API
  * View Timelines
  * Keyframes
  * CSS Variables
  * Custom Scrollbar Styling
* **No JavaScript**
* **No frameworks**

If you’re looking for React here, you missed the point.

---

## Credits & Disclaimer

* Dragon Ball characters © Akira Toriyama
* Fan-made UI concept for educational and experimental purposes only

---

## 🙌 Author

**Dileep kumawat**

- 📧 [dileepkumawat525@gmail.com](mailto:dileepkumawat525@gmail.com)
- 🔗 [LinkedIn](https://www.linkedin.com/in/dileep-kumawat/)

Feel free to connect or contribute!