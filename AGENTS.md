# AGENTS.md — Marcus Nesse Madland Portfolio

## Goal

Build a very minimal personal website for **Marcus Nesse Madland**, inspired by https://imgeself.github.io/.

The reference is a simple, text-first personal site/blog. Recreate its restraint, readability, spacing, and straightforward navigation—not its wording or identity. The final site should feel like a small, carefully maintained engineer's website, not a corporate landing page.

## Technology

- Prefer **Hugo** as a static site generator, with Markdown for blog posts.
- Use ordinary HTML templates and lightweight CSS. Avoid React, Next.js, component libraries, CSS frameworks, and client-side JavaScript unless genuinely necessary.
- A Hugo theme such as **Hello Friend** may be used as a starting point, but remove unnecessary theme features and branding. Do not rely on a theme if a smaller custom implementation is simpler.
- Make the website deployable as a static site on **GitHub Pages**.
- Keep configuration and content easy for someone new to Hugo to edit.

## Visual direction

- Minimal, quiet, text-focused, and fast.
- Dark background, light text, understated links, and subtle accents; use the reference site as a visual guide.
- Use a comfortable, narrow reading column with generous whitespace.
- Clean system or monospace-leaning typography. Prioritize legibility; avoid ornamental fonts.
- Simple text navigation, no giant hero graphics, no cards unless truly needed, no gradients, no parallax, no excessive animations.
- The site's visible name and page title should be **Marcus Nesse Madland**.
- Do **not** copy the reference site's “Hello World” introduction, terminal greeting, or other personal text.
- Keep the design responsive and accessible (semantic markup, keyboard-accessible links, visible focus states, good contrast, sensible image alt text).

## Information architecture

Keep navigation limited to:

1. **Home** (`/`)
2. **About** (`/about/`)
3. **Blog** (`/blog/`)

The homepage should show the name **Marcus Nesse Madland**, a very short description of the site, and simple navigation to About and Blog. No need for a project gallery, contact form, social media links, or invented professional details. Add these only if explicitly requested later.

The About page should contain exactly this short introduction, with basic punctuation and grammar polished but without expanding its claims:

> My name is Marcus Nesse Madland. I'm an engineer interested in game engines. Throughout my career, I've worked mostly as an animation programmer, but I enjoy all parts of game engines and graphics.
>
> Cheers from Norway.

Do not add a fabricated biography, employer history, education, achievements, profile photo, or other personal information.

## Blog

- The Blog page should list posts in a clean, simple, chronological list, with post titles and dates.
- Include **one** example post, clearly marked as placeholder content, so the site is easy to use as a template for future writing.
- Example title: **First Post**.
- Use a short, generic article (a few paragraphs of “lorem ipsum” or similarly obvious filler text) to demonstrate headings, paragraphs, links, an image, and an image caption.
- Include one or two **placeholder/stock images** for layout demonstration. Use properly licensed images (for example, from Unsplash with attribution if required), or locally generated placeholder assets; never imply the images depict Marcus or his actual work. If using a remote image, ensure the site does not break if the image fails to load. Prefer local optimized images with descriptive alt text.
- Store blog posts as Markdown files, with simple front matter for title, date, draft status, and optional description.
- The sample post should be easy to delete or replace; explain where to add future posts.
- Do not invent real technical articles or present filler as actual engineering work.

## Pages and behavior

- Simple shared header containing the name and navigation.
- Simple footer, e.g. `© 2026 Marcus Nesse Madland` (prefer automatic current year if straightforward).
- Working links, sensible page titles and meta descriptions, and readable URLs.
- Optional light/dark toggle only if it can be implemented unobtrusively; **dark mode as the default is enough**.
- RSS can use Hugo's built-in output if convenient. XML is not used for page layout; it is only relevant to generated feeds or sitemaps.
- No analytics, cookie banners, newsletter forms, or tracking by default.

## Quality bar

- The result should look intentionally simple rather than unfinished.
- Match the reference's calm typography and whitespace more closely than its exact code structure.
- Keep code small, understandable, and easy to maintain.
- Ensure the site works on mobile and desktop without horizontal scrolling.
- Optimize images and avoid unnecessary JavaScript or dependencies.
- Check the homepage, About page, Blog listing, and sample article before calling the work done.
- Verify the static build succeeds.

## Expected deliverables

1. A runnable Hugo site in the repository.
2. Home, About, Blog, and one placeholder article.
3. Minimal styling and responsive layout.
4. A short `README.md` explaining:
   - How to install Hugo and run the site locally.
   - How to create a new blog post.
   - How to replace/remove the placeholder article and images.
   - How to build and publish with GitHub Pages.

## Important instruction to the coding agent

**Do not overbuild this.** Prefer a handful of understandable templates and a small stylesheet to an elaborate design system. The site is a personal writing space for an engineer, not a product showcase. If a design choice is uncertain, choose the simpler option.
