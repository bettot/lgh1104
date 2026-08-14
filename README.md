# LGH 1104 - furniture planner

An interactive, to-scale floor plan of a 2 RoK / 54 m² apartment. Drag furniture around,
check what fits, share the result.

Everything lives in one file: `index.html`. No build step, no server, no dependencies.
Open it and it works, including offline.

---

## Publish it as a live web page (GitHub Pages, free)

You get a permanent address like `https://YOUR-NAME.github.io/lgh1104/` that opens on any
phone or computer. Takes about five minutes.

1. Sign in at [github.com](https://github.com) (create a free account if you don't have one).
2. Click **+** in the top right → **New repository**.
   - Repository name: `lgh1104`
   - Set it to **Public** (Pages needs this on a free account)
   - Tick **Add a README file**
   - Click **Create repository**
3. On the repository page click **Add file** → **Upload files**, drag `index.html` in,
   then click **Commit changes**.
4. Go to **Settings** (top of the repo) → **Pages** in the left sidebar.
   - Under *Source* choose **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → **Save**
5. Wait one or two minutes, then reload that Settings → Pages page. Your link appears at the
   top: `https://YOUR-NAME.github.io/lgh1104/`

Send that link to anyone. It opens straight into the planner.

**To update it later:** open `index.html` in the repository, click the pencil icon, paste the
new version, commit. The live page updates within a minute.

### Faster alternative, no account needed

Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag this whole folder onto
the page. You get a live link immediately. The catch: without an account the link expires
after a while, so GitHub Pages is better for anything you want to keep.

---

## Sharing a specific arrangement

Once the page is live, the **"Copy a link to this layout"** button builds an address that
carries the whole arrangement inside it, like:

```
https://YOUR-NAME.github.io/lgh1104/#p=[["Sofa 3-seat",220,90,...
```

Whoever opens that link sees exactly the layout you had on screen. Nothing is stored on any
server; the furniture positions travel inside the link itself.

---

## Sending it without publishing

`index.html` works as a plain file, so you can email it or put it in Dropbox. Anyone who
downloads it and opens it in a browser gets the full tool.

One warning: on phones, opening an emailed `.html` attachment is awkward. iPhones will
usually preview it in Mail; Android often needs a file manager first. If the people you're
sending it to are on phones, publish it and send the link instead.

---

## Saving your work

- **Copy a link to this layout** - the most reliable option, works everywhere
- **Save image** - renders a picture; on a phone press and hold it to save to your photos
- **Print / PDF** - prints just the plan, or saves it as a PDF
- **Save as file** - downloads a small `.json` you can reopen later with **Open a file**

The tool deliberately stores nothing in your browser, so refreshing the page starts over
unless you used one of the options above.

---

## About the drawing

Rebuilt from the architect's drawing dated 2020-02-17, scaled using its 0-5 m bar.
Interior envelope roughly 9.75 × 5.45 m.

The hatched items are fixed built-ins that cannot be moved: the kitchen run, the wardrobe
run between living room and bedroom, the shaft/cupboard/wardrobe/hat shelf in the hall, and
the bathroom fittings. Furniture that overlaps them turns red.

Room sizes are within a few centimetres of the drawing, but measure the real walls before
buying anything where a few centimetres decide it.
