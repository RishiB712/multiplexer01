# ⬡ Universal MUX & Gate Realizer

An advanced, interactive Digital Electronics simulator built to visualize Multiplexers (MUX) and N-Input Logic Gates. This tool provides a complete educational sandbox for understanding hardware routing, logic gate realization, and boolean mathematics—all wrapped in a sleek, hardware-accelerated neon UI.

## ✨ Features

* **Dynamic Multiplexer Architecture:** Seamlessly switch between 2:1, 4:1, 8:1, 16:1, and 32:1 MUX sizes. The UI, hardware inputs, and routing automatically scale.
* **Universal Gate Realizer (Auto-Config):** Automatically configure the MUX Data (D) lines to act as standard logic gates (AND, OR, NAND, NOR, XOR, XNOR) with 2 to 5 inputs.
* **Live Hardware Visualization:** Watch the active signal path flow through the MUX in real-time with an interactive, math-perfect SVG routing diagram.
* **Internal Gate Logic Engine:** See the equivalent cross-coupled logic gate breakdown for any MUX configuration.
* **Live Boolean Math & Canonical Forms:** * Watch the general boolean equation evaluate in real-time based on your select lines.
  * Auto-generates Sum of Products (SOP / Minterms) and Product of Sums (POS / Maxterms).
* **Interactive Truth Table:** An auto-generating characteristic table that highlights the active state based on current inputs.
* **Antigravity Particle Physics:** Features a custom HTML5 `<canvas>` background with glowing particles that repel from the user's cursor.

## 🚀 Getting Started

This project is built using **100% Vanilla Web Technologies**. There are no build steps, no external frameworks, and no `npm install` required.

1. Clone or download the repository.
2. Open the `index.html` file in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Start toggling the hardware input switches!

## 🛠️ Tech Stack

* **HTML5:** Semantic structure.
* **CSS3:** Glassmorphism (`backdrop-filter`), CSS Grid/Flexbox, and keyframe animations for signal flow.
* **Vanilla JavaScript:** Core logic engine, DOM manipulation, state management.
* **SVG:** Real-time, mathematically calculated vector graphic generation for circuits.
* **Canvas API:** Custom physics engine for the interactive background.

## 🎮 Usage Guide

1. **Select Architecture:** Use the top dropdowns to select your MUX size or choose a pre-configured Logic Gate.
2. **Toggle Inputs:** Click the pill-shaped switches in the "Hardware Inputs" panel to change the Select Lines (S) and Data Lines (D).
3. **Observe the Flow:** Watch the orange neon signal travel through the MUX block diagram based on your selected minterm path.
4. **Analyze the Math:** Check the "Live Boolean Math" panel to see exactly how your inputs evaluate to the final Output (Y).

## 👨‍💻 Author

**Rishi Bhuva**
* **Institution:** Marwadi University | Faculty of Engineering & Technology 
* **Course:** Digital Electronics 
* **Contact:** rish690712@gmail.com

---
*If you find this simulator helpful for your digital logic classes, feel free to star the repository!*
