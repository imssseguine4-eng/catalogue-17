# Il Risparmio Essenziale Blog

This repository contains the static HTML and CSS files for "Il Risparmio Essenziale" (The Essential Saving), a storytelling companion blog for the main `cataloguethisweek.com` website. The site is designed to explore the human stories behind saving money and how smart shopping can be a tool for a better life, built entirely without JavaScript.

## Project Overview

The blog's purpose is to find the narrative within the act of saving. It features stories that illustrate how planning grocery shopping around weekly flyers can impact families, individuals, and communities in meaningful ways. It supports the main `cataloguethisweek.com` platform by providing engaging, human-centric content that drives traffic from users looking for more than just discounts.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** Italian
*   **Theme:** Minimalist Clean (Utilizing a clean palette of white, light gray, and a single calming blue accent color).
*   **Font:** Inter (A highly readable, modern sans-serif font from Google Fonts, chosen for its clarity and simplicity).
*   **Tone of Voice:** Storytelling / Narrative

This results in a blog with a clean, elegant, and thoughtful feel that positions saving money as a part of a larger life story.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the minimalist theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid for a seamless experience on all screen sizes.
*   **Dependencies:** The only external resource is the "Inter" font fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                  # Homepage - Features the latest narrative articles
├── offers.html                 # A directory of weekly flyers, framed as starting points for new stories
├── about.html                  # About Us page explaining our storytelling mission
├── contact.html                # A simple, clean contact page
├── styles.css                  # All CSS styles for the website
├── article-kroger-us.html      # Story about digital coupons (US)
├── article-tesco-uk.html       # Story about Clubcard points (UK)
├── article-aldi-de.html        # Story about German efficiency (DE)
├── article-walmart-ca.html     # Story about budget stability (CA)
├── article-woolworths-au.html  # Story about fresh food and family (AU)
├── article-pick-n-pay-za.html  # Story about community savings (ZA)
└── README.md                   # This documentation file
```

### How to Add a New Article

Adding a new story is straightforward:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-supermarket.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-kroger-us.html`) and paste it into your new file.
3.  **Update Head Content:** In the `<head>` section, update the `<title>` and `<meta>` description/keywords tags to reflect the new story's topic and language.
4.  **Update Article Header:** Change the `<h1>` to the new story's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word story, maintaining the narrative tone and Italian language.
6.  **Update Sidebars:** Update the "Storie Correlate" list in your new article's sidebar. It is also best practice to add a link to your new story in the sidebars of the *other* existing articles.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Storie Recenti" section. Update the link, title, and excerpt to point to your new article file.
