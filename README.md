# consulting-website-1

Static landing page for an independent consulting business. Plain HTML and CSS, with no build step and no dependencies.

## Files

- `index.html`: the whole site (hero, services, testimonial, contact footer)
- `vercel.json`: Vercel configuration (clean URLs, basic security headers)

## Deploy to Vercel

1. Import this repository at https://vercel.com/new.
2. Leave the framework preset as **Other**. Leave the build command and output directory empty (the root folder is served as is).
3. Deploy. Every push to `main` redeploys automatically.

Or from the command line: `npx vercel --prod`.

## Edit

Replace the bracketed placeholders in `index.html` (name, service descriptions, testimonial, contact details). The accent colour is the `--accent` variable at the top of the stylesheet.
