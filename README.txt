
# Nagpure Decor & Events — Static Website

Multi‑page site with:
- Video background homepage
- Separate Contact page
- Booking page that emails to Gmail via Formspree (client‑side) or mailto fallback
- Gallery with albums (Weddings, Birthday, Grahapravesh, Events) + lightbox + filters
- Sticky gradient navbar with logo placeholder

## How to Use
1. Put your **logo** at `assets/images/logo.png` (PNG/JPG).
2. Put your **video** at `assets/video/hero.mp4` (short loop is best). Optionally add `hero.webm`.
3. Update contact info in `contact.html` and `footer` (WhatsApp link, phone, email).
4. **Booking emails to Gmail** (recommended: Formspree)
   - Create a free form at https://formspree.io/forms
   - Copy your endpoint like `https://formspree.io/f/abcdwxyz`
   - Open `booking.html` and set `data-formspree="YOUR_ENDPOINT"`.
   - Submissions will arrive in your Gmail (the email you verify with Formspree).
   - If JavaScript is disabled, the form falls back to a `mailto:` action.
5. **Gallery**
   - Add images to `assets/images/gallery/`
   - In `gallery.html`, duplicate `<div class="item" data-album="..."><img src="..."></div>`
   - Use `data-album` values: `weddings`, `birthday`, `grahapravesh`, `events`.
6. Deploy to any static host (Netlify, Vercel, GitHub Pages) or your cPanel.

## Customization
- Colors & gradients: edit `:root` in `assets/css/style.css`
- Fonts: link Google Fonts in `<head>` if you want Croissant One for headings
- SEO: add meta description and Open Graph tags in each page head
- Performance: compress images (WebP) and use a short 5–8s hero video

Enjoy!
