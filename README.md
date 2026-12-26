# torem-website

Minimal website for [torem](https://github.com/dipak-01/torem), written in **Blood** (`0.0.23`) using `pkg/http`.

## Run locally

```sh
blood build torem_website.main -o ./torem-website
./torem-website
# http://localhost:8080
```

## Export static site

```sh
./torem-website --export dist
```

Outputs a standalone `dist/index.html` ready for **Cloudflare Pages** (`wrangler.toml`) or **Vercel** (`vercel.json`).

## Test

```sh
blood check && blood test && blood lint
```
