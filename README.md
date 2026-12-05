# AWO Multi-Code Encryptor

A single-file, browser-based source code encoder for **PHP**, **JavaScript**, and **HTML/CSS** — built by **AWO**. No backend, no dependencies, no installation. Open the file, paste your code, and get an obfuscated/encoded version instantly.

![Theme](https://img.shields.io/badge/theme-cyber--hacker-00e676?style=flat-square)
![Stack](https://img.shields.io/badge/stack-HTML5%20%7C%20CSS3%20%7C%20JS-121212?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-39ff9a?style=flat-square)

---

## ✨ Features

- **Multi-language support**
  - 🐘 PHP — wraps code in a `base64_decode` + `eval()` loader
  - 🟨 JavaScript — wraps code in a `atob()` + `Function()` loader
  - 🌐 HTML/CSS — wraps a full page in an encoded `document.write()` loader
- **Layered encoding** — choose 1 to 3 layers of Base64 encoding for extra obfuscation
- **One-click actions** — Encrypt, Copy, Download, Clear, PHP sample loader
- **Live byte counters** — see input/output size in real time
- **Day / Night mode** — dark hacker-green theme by default, with a light mode toggle (saved in `localStorage`)
- **Animated code-rain background** — subtle Matrix-style effect in dark mode (auto-disabled for users with reduced-motion preference)
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript in one file
- **Quick links menu** — YouTube, Portfolio, Hosting, GitHub, Facebook, WhatsApp

---

## 🚀 Getting Started

No build step, no npm install. Just open the file in any modern browser.

```bash
git clone https://github.com/<your-username>/awo-multi-code-encryptor.git
cd awo-multi-code-encryptor
```

Then open `index.html` (also saved as `index.html5`) directly in your browser, or serve it locally:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Visit `http://localhost:8000` in your browser.

---

## 🛠 How to Use

1. **Paste your source code** into the input box.
2. **Select the code type**: PHP, JavaScript, or HTML/CSS.
3. **Choose encoding layers** (1–3) — more layers means more nested encoding.
4. Click **🔒 Encrypt Source Code**.
5. **Copy** the result or **Download** it as a ready-to-use file.

> **Note:** This tool performs reversible Base64-based encoding/obfuscation, not cryptographic encryption. It is meant to make source code harder to read at a glance (e.g. for deployment or distribution), not to provide security against a determined reader.

---

## 📂 Project Structure

```
awo-multi-code-encryptor/
└── index.html   # Full app: markup, styles, and logic in one file (also index.html5)
```

---

## 🎨 Customization

All colors are CSS custom properties defined under `:root` (dark theme) and `body.light` (light theme), so the palette can be restyled without touching the layout or logic:

```css
:root {
  --bg: #020a05;
  --primary: #00e676;
  --accent: #b6ff3b;
  /* ... */
}
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Push and open a PR

---

## 📄 License

Released under the [MIT License](LICENSE).

---

## 👤 Author

**AWO** (Abdullah)
- YouTube: [@abdullahofficial.195](https://www.youtube.com/@abdullahofficial.195)
- GitHub: [Abdullah-king-on](https://github.com/Abdullah-king-on)
- Facebook: [abdullahwainceofficial](https://www.facebook.com/abdullahwainceofficial)
- WhatsApp: [Contact](https://wa.me/923480752989)
