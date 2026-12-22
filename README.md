# ClipSutra Legal Pages (GitHub Pages)

Is folder mein sirf static HTML files hain (`index.html`, `terms.html`, `privacy.html`, `.nojekyll`).

## GitHub par Push & Live karne ke Steps

1. GitHub par ek naya **Public** repository banayein (jaise `clipsutra-legal`).
2. Is `clipsutra-legal` folder ke andar ki files ko us repo mein upload/push karein.
3. GitHub repo -> **Settings** -> **Pages** -> **Source: Deploy from a branch** -> **Branch: `main` / `(root)`** -> **Save**.
4. Aapke live URLs kuch aise banenge:
   - **Home:** `https://<your-username>.github.io/clipsutra-legal/`
   - **Terms of Service:** `https://<your-username>.github.io/clipsutra-legal/terms.html`
   - **Privacy Policy:** `https://<your-username>.github.io/clipsutra-legal/privacy.html`
5. **TikTok `URL properties` Verify karne ke liye:**
   - TikTok Developer Portal -> `URL properties` -> **URL Prefix** mein `https://<your-username>.github.io/clipsutra-legal/` daalein.
   - TikTok jo `.txt` verification file dega, use isi `clipsutra-legal` repo ke root mein upload/push karein aur **Verify** dabayein.
