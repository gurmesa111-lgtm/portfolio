# Personal Portfolio

A personal portfolio website written in semantic HTML5 for the **Internet Programming I** course (**Chapter 2: HTML Fundamentals, Forms, Multimedia & HTML5**).

**Author:** Gurmesa Borana  
**University:** Addis Ababa Science and Technology University (AASTU)  
**Department:** Software Engineering  

---

## Pages & Structure

- **`index.html`** — Main portfolio home page featuring:
  - Header with custom canvas logo, profile image, tagline, modal "Hire me" dialog, and navigation bar.
  - Semantic sections for **About Me** (with audio introduction), **What Inspires Me** (quote and embedded YouTube talk), **Skills** (lists, roadmap, tools, skill meters, and canvas bar chart), **Projects** (featured highlights and code snippets), **Education** (course grade records and degree progress bar), and **Contact** (contact details, image map, Google Maps campus embed, and interactive message form).
- **`projects.html`** — Comprehensive projects page featuring:
  - Summary table with machine-readable `<time>` dates and anchor jump links.
  - Project articles for **Simple Calculator** (including video demo with WebVTT captions), **Library Management System**, and **Text-based RPG Game**, each with collapsible `<details>/<summary>` implementation walkthroughs and technology lists.
  - Useful links section.
- **`thank-you.html`** — Form submission confirmation page for POST form requests with semantic header, main, and footer structure.

---

## HTML & Web Technologies Covered

### Part I: Core HTML
- Document skeleton, headings, paragraphs, and formatting elements (`<b>`, `<strong>`, `<i>`, `<em>`, `<mark>`, `<sup>`, `<sub>`).
- Quotations and code snippets (`<blockquote>`, `<q>`, `<cite>`, `<code>`, `<pre>`).
- Hyperlinks (relative anchors, section jumps, page links, email, phone, and PDF download).
- Media and images (`<img>`, client-side image map `<map>/<area>`, and favicon).
- Lists (ordered, unordered nested, and description lists `<dl>/<dt>/<dd>`).
- Data tables with captions, headers (`<thead>`), body (`<tbody>`), footers (`<tfoot>`), `rowspan`, and `colspan`.

### Part II: Forms, Multimedia & HTML5
- **Semantic Structure & Metadata:** Full HTML5 semantic layout (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) and metadata tags (viewport, description, keywords, author).
- **Forms & Validation:** Complete contact form with grouped `<fieldset>`s, `<legend>`s, matching `<label>`/`<input>` associations, `<select>` with `<optgroup>`, `<textarea>`, and validation constraints (`required`, `pattern`, `min`, `max`, `step`).
- **Form Submission:** Secure HTTP `POST` submission with `multipart/form-data` encoding.
- **Multimedia:** Audio player (`<audio>`), video player (`<video>`) with poster image, dual sources (MP4/WebM), and WebVTT closed captions (`<track>`).
- **Embedded Content:** Responsive embedded YouTube presentation and interactive Google Maps campus location via `<iframe>` with descriptive titles.
- **Interactive HTML5 Elements:** Native modal pop-up (`<dialog>`), collapsible sections (`<details>/<summary>`), skill level gauges (`<meter>`), and task progress bar (`<progress>`).
- **Machine-Readable Semantics & Entities:** Standard `<time datetime="...">` timestamps, accessible abbreviations (`<abbr>`), and HTML character entities (`&copy;`, `&lt;`, `&gt;`, `&amp;`, `&nbsp;`).
- **HTML5 Canvas:** Programmatic 2D vector drawing (`<canvas>`) rendering a personal circular monogram logo and a skills bar chart.

---

## How to View

1. **Recommended (Live Server):**  
   Open the folder in **VS Code**, right-click `index.html` (or `projects.html`), and choose **"Open with Live Server"** (or visit `http://127.0.0.1:5500`). This ensures video captions (`.vtt`) and embedded media load properly without local browser file restrictions.
2. **Direct Browser:**  
   Double-click `index.html` to open it directly in any modern web browser.
