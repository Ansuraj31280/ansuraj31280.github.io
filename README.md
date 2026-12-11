# sophia-watson.github.io

This is the source for my portfolio website, served by GitHub Pages at https://sophia-watson.github.io. It is plain HTML and CSS with no build step: `index.html` holds all the text, `style.css` holds the look, and `images/` holds the pictures.

## Adding your photo

Upload a photo to the `images` folder and name it exactly `photo.jpg`. On GitHub you can do this by opening the `images` folder, choosing **Add file → Upload files**, and dragging the photo in. A roughly square photo with your face near the center works best, because the site crops it to a circle. Until the file exists, the site shows a dashed placeholder in that spot, so nothing looks broken in the meantime. If your photo is a PNG, either rename it to `photo.jpg` after converting it, or change `images/photo.jpg` to `images/photo.png` near the top of `index.html`.

## Adding your cover letter

There are two ways, and you can use both. The first is to paste the text into the page: open `index.html`, find the section that starts with `<section class="band letter-band" id="cover-letter">`, and replace the placeholder paragraphs with your own, keeping each paragraph inside its own `<p>` and `</p>` tags. When you're done, delete the line that says "Placeholder text. Replace these paragraphs…" and change `class="letter placeholder"` to `class="letter"` so the dashed outline goes away.

The second is to upload a PDF to the main folder of the repository (next to `index.html`) named exactly `cover-letter.pdf`. A "Download cover letter (PDF)" button appears on the page automatically once the file is there. If you only want the PDF, you can delete the whole `<div class="letter placeholder">…</div>` block.

## Adding a new project later

Each project is one `<article class="card">…</article>` block inside the Projects section of `index.html`. Copy an existing block, paste it below the last one, and change the link, title, description, tags and picture. Put the picture in `images/` and point the `src` at it.

## Editing and publishing

Any edit you commit to the `main` branch, whether in the GitHub web editor (press `.` on the repository page to open it) or from your own computer, goes live within a minute or two. If the site ever stops updating, check **Settings → Pages** and make sure the source is "Deploy from a branch", branch `main`, folder `/ (root)`.
