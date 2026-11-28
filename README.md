# Demo business website

A fictitious business website used in demo videos. Every change to the `main`
branch goes live automatically at **https://lindenhof-kinderwerkstatt.vercel.app**
about a minute later. No build step: the files are served exactly as they are.

## Updating the site (no developer needed)

1. Open https://github.com/gugell/lindenhof-kinderwerkstatt and sign in.
2. **Replace or add files:** click **Add file → Upload files**, drag your
   `index.html` and images in (a file with the same name replaces the old one),
   then click **Commit changes**.
3. **Edit a file in the browser:** open the file, click the pencil icon, edit,
   then **Commit changes**.
4. **Delete a file:** open it, click **⋯ → Delete file**, then **Commit changes**.
5. Wait about a minute and reload the site.

Keep the page at `index.html` in the top folder. Put images anywhere (for
example `images/`) and reference them with relative paths such as
`images/photo.jpg`.

## Tips for the Yayando import demo

- The import reads the page's **text** (and any `application/ld+json`
  structured data). Put the business name, address, opening hours, prices,
  phone and email in the HTML as text, not only inside images.
- It doesn't run JavaScript, so content added by scripts is invisible to it.
- Keep `index.html` under ~1 MB.

## Housekeeping

- `vercel.json` and `robots.txt` keep search engines from indexing this demo
  site. Please leave them in place.

## Changing the look

Colours and fonts are set at the top of `styles.css` (the block marked
"Change the look here"). Change a value there and it updates everywhere.
