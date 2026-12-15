# Samriddh India Foundation website

Static site for The SIF Foundation, published with GitHub Pages.

## Preview locally

Open `index.html` in a browser, or run:

```bash
python3 -m http.server 4173
```

## Custom domain

The site uses `www.thesif.in` as its custom domain. In GoDaddy DNS, configure:

- `CNAME` record: host `www`, points to `ajaysingh5267.github.io`
- `A` records for host `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`

DNS changes can take time to propagate. Once GitHub Pages recognizes the domain, enable **Enforce HTTPS** in the repository's Pages settings.
