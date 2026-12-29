# Sign-Up Form

A practice project built for **The Odin Project** (Intermediate HTML and CSS Course — Sign-Up Form).

The goal of this project is to practice building a clean, responsive form layout using semantic HTML and modern CSS—including Flexbox, custom web fonts, container queries, and native form validation states.

## Features

- Split-screen layout with a full-height sidebar and centered form section
- Custom **Norse** web font (`woff2` / `otf`) with container-query scaling (`cqw`) for the Odin logo text
- Two-column Flexbox sign-up form with First Name, Last Name, Email, Phone Number, Password, and Confirm Password fields
- Native HTML5 password complexity validation (`pattern` + `required`)
- Visual validation and focus feedback using CSS `:focus`, `:user-valid`, and `:user-invalid`
- Hover states on the **Create Account** button and **Log in** link
- Linked photo attribution pinned to the bottom of the sidebar

> **Note:** This is a static HTML/CSS practice project (`action="#"`), so form submission and JavaScript password-matching checks are not implemented.

## Built With

- HTML5
- CSS3 (Flexbox, Container Queries, `@font-face`, `:user-valid` / `:user-invalid`)

## Project Structure

```text
sign-up-form/
├── assets/
│   ├── fonts/
│   │   ├── Norsebold.otf
│   │   └── Norsebold.woff2
│   └── images/
│       ├── halie-west-25xggax4bSA-unsplash.jpg
│       └── odin-lined.png
├── index.html
├── styles.css
└── README.md
```

## Getting Started

1. Clone or download this repository.
2. Open `index.html` directly in your web browser (or serve it with a local dev server).

## Credits

- Project curriculum and Odin logo assets by [The Odin Project](https://www.theodinproject.com/).
- Background photo by [Halie West](https://unsplash.com/@haliewestphoto) on [Unsplash](https://unsplash.com/photos/25xggax4bSA).
