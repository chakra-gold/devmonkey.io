# devmonkey.io
Platform infrastructure, DevOps, and lots of code

## Recap (2024)

Two commits, both on 2024-07-05, and none since then. What the repository holds today is a static login page mockup
for devMonKey.io: an animated, pure-CSS monkey holding a key, the logo, a username and password form, a "Forgot your
password?" link and "Sign In" / "Create Account" buttons. The form is not wired to anything (no JavaScript, no backend).
History: [`CHANGELOG.md`](CHANGELOG.md).

## Stack

- Plain HTML (`index.html`) and CSS (`style.css`, with the Roboto font from Google Fonts)
- No build step and no dependencies

## Running

Open `index.html` in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## License

MIT, see [`LICENSE`](LICENSE).
