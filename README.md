<a id="readme-top"></a>

<div align="center">

# Readin Sinjung — Sample Academy Website

**A one-page sample website for a Korean reading & essay academy, built around its motto "pouring water into a bottomless jar": the water leaks, but it grows bean sprouts on the way down.**

[![Live](https://img.shields.io/badge/demo-live-brightgreen)](https://readin-opal.vercel.app)
![Static](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-blue)

**English** · [한국어](./README.ko.md)

[View the site](https://readin-opal.vercel.app)

</div>

---

## 📄 Sections

| Section | What it shows |
|---|---|
| Hero | Title, dictionary-style note, and an animated broken jar (canvas + SVG) |
| Philosophy | Why a "bottomless jar": what leaks and what stays |
| 90-minute class | The lesson flow, with a manuscript-paper correction example |
| Classes | Four classes by grade |
| Book of the month | A selectable bookshelf |
| FAQ | Questions and answers in `<details>` |
| Closing | Growing bean sprouts and a consultation form |

> [!NOTE]
> This is a sample. The consultation form only validates input and shows a message; nothing is sent anywhere. The hero's pour count is kept in `localStorage`.

## 🚀 Run locally

```bash
git clone https://github.com/Reasonofmoon/readin.git
cd readin
python -m http.server 4173   # → http://localhost:4173
```

There is no build step: the site is `index.html`, `main.js` and `styles.css`.

## 🎨 Design

The design brief, color tokens, fonts (Bagel Fat One, Gowun Batang, Nanum Pen Script) and layout plan are in [tasks/website-plan.md](./tasks/website-plan.md).

<div align="center">

<a href="#readme-top">⬆ Back to top</a>

</div>
