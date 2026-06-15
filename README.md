# RenderPix Examples

### Ready-to-use examples for generating images from HTML using the [RenderPix API](https://renderpix.dev)

![RenderPix](https://img.shields.io/badge/RenderPix-API-22d3ee)
![License](https://img.shields.io/badge/license-MIT-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

RenderPix converts HTML + CSS to images via a simple REST API — no Puppeteer, no headless Chrome to manage. Pick an example below, clone it, and start generating images in minutes.

## Examples

| Repository | Description | Stack |
|---|---|---|
| [og-image-nextjs](https://github.com/renderpix-examples/og-image-nextjs) | Auto-generate OG images for blog posts | Next.js 14, TypeScript |
| [instagram-carousel-n8n](https://github.com/renderpix-examples/instagram-carousel-n8n) | Instagram carousel automation (1080×1350) | n8n, HTML |
| [bulk-certificates](https://github.com/renderpix-examples/bulk-certificates) | Bulk certificate generation from CSV | Node.js |
| [invoice-generator](https://github.com/renderpix-examples/invoice-generator) | Invoice image REST API | Node.js, Express |

## Quick Start

**1. Get an API key** — [Sign up free at renderpix.dev](https://renderpix.dev)

**2. Pick an example** from the table above and clone it:
```bash
git clone https://github.com/renderpix-examples/<repo-name>
cd <repo-name>
cp .env.example .env   # add your RENDERPIX_API_KEY
```

**3. Follow the README** in each repo — all examples are runnable in under 5 minutes.

## Common Patterns

### Template Variables — `{{name}}` syntax

Pass data separately from your HTML template:
```js
// Instead of building HTML strings with interpolation:
const html = `<h1>${title}</h1>`;  // fragile

// Use RenderPix template variables:
fetch('https://api.renderpix.dev/v1/render', {
  method: 'POST',
  body: JSON.stringify({
    html: '<h1>{{title}}</h1>',
    vars: { title: 'My Post' }
  })
});
```

### Batch Rendering — multiple images in one call

Generate many images without multiple round-trips:
```js
fetch('https://api.renderpix.dev/v1/batch', {
  method: 'POST',
  body: JSON.stringify({
    jobs: [
      { html: template, vars: { name: 'Alice' }, width: 1200, height: 630 },
      { html: template, vars: { name: 'Bob' }, width: 1200, height: 630 },
    ]
  })
});
```

### Async Callback — webhook for large batches

For 100+ images, use the webhook option so you don't block on the response:
```js
fetch('https://api.renderpix.dev/v1/batch', {
  method: 'POST',
  body: JSON.stringify({
    jobs: [...],
    webhook: 'https://your-server.com/webhook/done'
  })
});
// RenderPix calls your webhook when all images are ready
```

### Format Selection — PNG vs JPEG vs WebP

```js
{ html: '...', format: 'png' }    // lossless, supports transparency
{ html: '...', format: 'jpeg' }   // smaller file size, no transparency
{ html: '...', format: 'webp' }   // best compression, modern browsers
```

## Related Resources

- [How RenderPix Works](https://renderpix.dev/blog/html-to-image-api-how-it-works.html)
- [OG Images with Next.js](https://renderpix.dev/blog/og-images-nextjs.html)
- [Instagram Carousel with n8n](https://renderpix.dev/blog/instagram-carousel-n8n.html)
- [Bulk Certificate Generation](https://renderpix.dev/blog/batch-certificate-generation-n8n.html)
- [Dynamic Certificate Generation](https://renderpix.dev/blog/dynamic-certificate-generation-html.html)
- [Invoice Generation](https://renderpix.dev/blog/pdf-invoice-generation-html.html)
- [OG Image Generator Open Source](https://renderpix.dev/blog/og-image-generator-open-source.html)
- [Puppeteer Alternatives 2026](https://renderpix.dev/blog/puppeteer-alternatives-2026.html)
- [Satori Alternative](https://renderpix.dev/blog/satori-alternative-html-to-image-nodejs.html)
- [RenderPix Documentation](https://renderpix.dev/docs.html)

## Contributing

PRs welcome! Each example lives in its own repo:
- [og-image-nextjs](https://github.com/renderpix-examples/og-image-nextjs)
- [instagram-carousel-n8n](https://github.com/renderpix-examples/instagram-carousel-n8n)
- [bulk-certificates](https://github.com/renderpix-examples/bulk-certificates)
- [invoice-generator](https://github.com/renderpix-examples/invoice-generator)

Have an example you'd like to add? Open an issue or PR in the relevant repo.

## License

MIT
