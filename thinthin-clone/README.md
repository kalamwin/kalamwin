# ThinThin site – copy for editing

A static copy (HTML/CSS/JS/images) of thinthincleanfood.com, downloaded on 2026-12-16.
The original Google Tag Manager / AdTech tracking scripts were removed.

## Open it
```bash
cd thinthin-clone/site && python3 -m http.server 8000
```
Then open http://localhost:8000

## Pages
- `site/index.html` – home page
- `site/สั่งอาหาร/` – order food
- `site/เมนูทั้งหมด/` – full menu
- `site/วิธีการจัดส่ง/` – delivery & storage
- `site/our-reviews/` – reviews
- `site/ติดต่อเรา/` – contact

Images are in `site/wp-content/uploads/`. Text is in the HTML (Elementor markup);
search for the Thai text you want to change.
Links to pages that weren't downloaded (such as /en/) still point at the original site.
