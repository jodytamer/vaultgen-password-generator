# VaultGen — Secure Password Generator

A sleek, client-side password generator built with HTML5, modern CSS3 animations, and vanilla JavaScript. VaultGen generates high-entropy passwords directly in your browser with zero external servers or tracking.

🔗 **Live Demo:** [jodytamer.github.io/vaultgen-password-generator](https://jodytamer.github.io/vaultgen-password-generator/)
![Uploading image.png…]()


---

✨ Features

- **100% Client-Side Generation:** Passwords are generated locally in the browser—nothing is ever stored or transmitted over a network.
- **High-Entropy Character Set:** Generates 13-character passwords combining uppercase and lowercase letters, numbers, and special symbols.
- **Animated Glowing Input:** Layered `conic-gradient` rotating borders and ambient blur effects that respond smoothly on hover and focus.
- **Tactile 3D Button:** Multi-layered button with custom `cubic-bezier` spring transitions for realistic press feedback.
- **One-Click Clipboard Copy:** Copies the generated password instantly and triggers a smooth slide-in confirmation toast.

---

🛠️ Tech Stack

- **HTML5:** Semantic layout (`navbar`, hero header, and tool card structure)
- **CSS3:** Custom keyframe rotations, `conic-gradient` borders, radial grid background, and GPU-accelerated `transform` transitions
- **JavaScript (ES6+):** DOM manipulation, randomized password generation, and Clipboard API integration
- **Google Fonts & Font Awesome:** `Plus Jakarta Sans` typography and vector UI icons

---

📂 Project Structure

```text
vaultgen-password-generator/
├── index.html   # Page structure, hero section, and generator card
├── style.css    # Lavender grid theme, glowing border animations, 3D button, and toast styles
├── index.js     # Password generation logic and clipboard copy handler
└── README.md    # Project documentation
