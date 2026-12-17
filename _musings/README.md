# Publishing to Musings

Musings is Jake's blog: what he's building, how AI plays out inside real companies, and whatever else is on his mind. There are no tags or categories.

**It's hidden until the first piece is ready.** Nothing on the live site links to it, and GitHub Pages doesn't serve this folder because its name starts with an underscore. Keep it that way: templates live here, published pages go in `/musings/`.

| File here | What it's for |
|---|---|
| `article.html` | Template for one piece |
| `index.html` | Template for the list at `/musings/` |
| `homepage.html` | Nav link, homepage section and its CSS |

Words in CAPITALS in the templates are placeholders. Replace all of them.

## Publish a piece

Jake will hand you a Markdown file, a finished page or rough text. There's no build step, so you turn it into HTML yourself.

1. **Keep his words.** Fix typos, but ask before rewriting, cutting or adding claims. Never invent a piece, date or fact to fill space.
2. **Pick a slug** in lowercase with hyphens, such as `start-with-the-boring-one`. It becomes the URL, so don't change it once it's live.
3. **Copy `article.html`** to `/musings/<slug>/index.html` and fill it in:
   - The title goes in `<title>`, `og:title` and the `<h1>`. Leave the Markdown's own `#` title out of the body.
   - The one-line summary goes in the description, `og:description` and `.dek`. If he didn't write one, draft it and show him.
   - Use the publish month for the date. For read time, divide the word count by 220 and round up.
   - Put the body in `.prose`. `##` becomes `<h2>`, `###` becomes `<h3>` and `>` becomes `<blockquote>`, which shows as a large pull quote. Paragraphs, lists, links, images and code blocks are already styled. Escape `&`, `<` and `>` in text and code.
   - Images go in the same folder. Use absolute paths, like `/musings/<slug>/photo.jpg`, and write alt text.
4. **Choose the ending.** If the piece is about work, keep the dark `.band` section and write it for that topic. Otherwise delete it.
5. **Illustration (optional).** Save it as `/musings/<slug>/art.svg`, 640×400, with flat colors and thick dark outlines like the logo. Without one, delete the `.art` div in the article, delete the `.art` span in the lead block and change `class="lead"` to `class="lead no-art"`.
6. **List it.** For the first piece, follow the next section. After that, update both `/musings/index.html` and the homepage:
   - The newest piece is the `.lead` block.
   - Older pieces go in one list right after the lead, newest first. The homepage shows three at most; `/musings/` shows all of them.

   ```html
   <ul class="pieces">
       <li>
           <a class="piece" href="/musings/<slug>/">
               <span class="when">December 2026</span>
               <span><b>Title</b>One-line summary</span>
               <span class="when">3 min</span>
           </a>
       </li>
   </ul>
   ```

7. **Link it from "Where I can help" (optional).** If it fits one of the stages, add this under that stage's `.stage-help` on the homepage:

   ```html
   <p class="stage-read">Read: <a href="/musings/<slug>/">Title</a></p>
   ```

## First piece only: turn Musings on

1. Copy `index.html` to `/musings/index.html` and fill in the lead block.
2. Add the three snippets in `homepage.html` to the homepage, where each comment says.

## Before you ship

- Run `grep -rnE "PIECE|ONE LINE|MONTH YEAR|N min|ART DESC|ARTICLE BODY|QUESTION THE" index.html musings/`. It should find nothing.
- Serve the site and check the homepage, `/musings/` and the piece on desktop and at 375px wide.
- Show Jake the result and get his OK. Pushing to `main` puts it live.

The nav is repeated on the homepage, on every page in `/musings/` and in `article.html` and `index.html` here. If you change it, change it in all of them.
