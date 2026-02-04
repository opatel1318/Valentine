# Valentine's Day "Yes or No" Website 💕

A simple, cute **Will you be my Valentine?** page with a Yes button and a No button that runs away when you try to click it.

## How to use it

1. **Open the site**  
   Double-click `index.html` to open it in your browser, or right-click → Open With → your browser.

2. **Preview while editing in Cursor**  
   Right-click `index.html` in the file tree → **Open with Live Server** (if you have the Live Server extension), or just open the file path in Chrome/Safari.

3. **Personalize it**  
   - Change the question: edit the `<h1>` text in `index.html` (e.g. add her name).  
   - Change the “Yes” message: edit the `.celebration` section (the `<h2>` and `<p>`).  
   - **Zootopia image:** The site uses `images/judy-and-nick.png` (one image of you two). See `images/README.md`.

4. **Share it so it opens on her phone**  
   Don’t just email the file — put the site online and send her a **link**. When she taps the link on her phone, it opens in her browser like any website.

   **Easiest: Netlify (no account needed to try)**  
   1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop).  
   2. Drag your **entire** `valentine-site` folder (the one that contains `index.html` and the `images` folder) onto the page.  
   3. Netlify will give you a link like `https://random-name-123.netlify.app`.  
   4. Copy that link and email or text it to her. She opens it on her phone and it just works.

   **Alternative: GitHub Pages**  
   1. Create a GitHub account if you don’t have one, then create a new repository.  
   2. Upload everything inside `valentine-site` (so `index.html` and the `images` folder are in the **root** of the repo).  
   3. Go to the repo → Settings → Pages → Source: Deploy from branch → choose `main` and `/ (root)` → Save.  
   4. After a minute you’ll get a link like `https://yourusername.github.io/repo-name/`. Send her that link.

   **Why a link and not an attachment?**  
   If you email the HTML file, she’d have to download it, unzip (if you zipped it), and open the file. On a phone that’s awkward and sometimes images don’t load. A link works on any phone, no download.

No build step or install needed—just HTML, CSS, and a little JavaScript.
