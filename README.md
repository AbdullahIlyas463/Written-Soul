# The Written Soul — stories by Abdullah Ilyas

A bilingual (English / اردو) story website in plain HTML, CSS and JavaScript.
No installation or build step. Double-click `index.html` to preview.

## Files
- `index.html` – page layout (header, hero, about, footer)
- `style.css`  – colours, fonts, spacing (colours are at the top, in `:root`)
- `script.js`  – search, filters, reader (you do not need to touch it)
- `stories.js` – **all the stories**. This is the only file you edit to add a story.

## How to add a new story (3 steps)
1. Open `stories.js` and scroll to the bottom, to the line
   `ADD NEW STORIES BELOW THIS LINE`.
2. Put a **comma** after the closing `}` of the last story, then paste the template
   below *above* that marker line and fill it in.
3. Save and refresh the page. The card, the filter button, the story count and the
   reader all appear automatically. Then upload the folder to GitHub/Netlify as before.

### Template (copy this)
```js
,
{
  "id": "my-new-story",
  "title": "My New Story",
  "urduTitle": "میری نئی کہانی",
  "category": "Emotional",
  "genre": "Drama · Hope",
  "readingTime": "5 min",
  "quote": "One memorable line from the story.",
  "urduQuote": "کہانی کی ایک یادگار سطر۔",
  "cover": "dusk",
  "symbol": "✦",
  "english": [
    "First paragraph.",
    "Second paragraph.",
    "\"A line of dialogue,\" she said."
  ],
  "urdu": [
    "پہلا پیراگراف۔",
    "دوسرا پیراگراف۔"
  ]
}
```

### Field guide
- `id` – unique, lowercase, hyphens, no spaces (never reuse one).
- `title` / `urduTitle` – titles. `urduTitle` is optional.
- `category` – any word you like (Romantic, Emotional, Psychological, Philosophical, Mystery…).
  A **new** category automatically gets its own filter button.
- `genre` – short tagline shown on the card, e.g. `Romance · Regret`.
- `readingTime` – e.g. `6 min`.
- `quote` / `urduQuote` – the line shown on the card and above the story.
- `cover` – card colour: `dusk`, `ink`, `sky`, `rail`, `rose`, `mirror`, `storm`, `mist`, `ember`, `night`, `default`.
- `symbol` – the big symbol/text on the card cover (e.g. `✉`, `∞`, `07:15`).
- `english` / `urdu` – the story. **One quoted line per paragraph**, separated by commas,
  in the same order you want them shown. Each separate line you write becomes its own paragraph,
  so the story keeps exactly the layout you give it.
  - Wrap words in `*single stars*` for *italics*, `**double stars**` for **bold**.
  - Inside a paragraph, a double quote must be written `\"` (or use curly quotes “ ”).
- English-only story? Delete the `"urdu"` and `"urduTitle"` lines — the Urdu button hides itself.

### Common mistakes
- Forgetting the comma between two stories → the site goes blank.
- Forgetting a comma between paragraphs.
- Using a plain `"` inside a paragraph without `\`.

## Other changes
- Colours / fonts: `style.css` (top of the file).
- Author name: `index.html` (search "Abdullah Ilyas").
- The reader opens a story by link too: `index.html#story=the-last-train`.
