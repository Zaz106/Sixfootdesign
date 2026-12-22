![Six Foot Design Co, on desktop and mobile](.github/assets/banner.jpg)

# Six Foot Design Co

The website for [Six Foot Design Co](https://www.sixfootdesignco.co.za), a Johannesburg design studio. It shows the studio's work, answers common questions and turns visitors into enquiries. I designed and built it.

**[See it live](https://www.sixfootdesignco.co.za)**

![The home page resizing from 1440px to 390px](.github/assets/demo.webp)

## What's in it

- **Portfolio:** a project grid with four detailed project pages.
- **Studio pages:** home, about, shop, FAQ, contact and legal.
- **Enquiry form:** sends one branded email to the studio and one to the client, with rate limiting, validation and bot checks on the server.
- **Motion:** headlines and sections animated with GSAP and CSS.
- **Search and security:** page metadata, a sitemap and a strict content security policy.

## Built with

Next.js 16, React 19, TypeScript, CSS Modules, GSAP and Resend. Hosted on Vercel.

## Run it

```bash
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). The site runs without any keys. To send real emails from the form, add these to `.env.local`:

```
RESEND_API_KEY=
FROM_EMAIL=
BUSINESS_EMAIL=
```
