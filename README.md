![The Journal Theme v1.0](screenshot1.jpg)


# Journal — Tumblr Theme

A responsive editorial-style Tumblr theme designed for blogs, journals, and online publications. Journal uses a navy, cream, and gold visual palette, with configurable typography, a customizable hero section, article previews, pagination, a sidebar, and a styled Ask page layout.

## Features

- Responsive layout for desktop, tablet, and mobile browsers.
- Customizable blog title and description in the header.
- Hero section with editable eyebrow, heading, description, button text, and button URL.
- Hero background color picker and optional uploaded background image.
- Theme-wide background, ink, accent, and card color settings.
- Selectable body font.
- Optional hero, sidebar, and search display controls.
- Article layouts for Tumblr text, photo, photoset, quote, link, chat, answer, audio, and video posts.
- Native Tumblr Read More support for text posts.
- Tumblr pagination controls.
- Sidebar follow card and search form.
- Ask page styling around Tumblr's embedded Ask form.
- Dynamic Follow link that uses the current blog's Tumblr username.
- Browser favicon sourced from the blog's Tumblr avatar.

## Installation

1. **Back up your current theme.** Open **Edit HTML**, copy the existing code, and save a copy on your computer before replacing anything.
2. Open your blog's **Edit appearance** / **Customize** page.
3. Choose **Edit HTML**.
4. Replace the existing theme code with the complete Journal theme HTML.
5. Choose **Update Preview**, check the desktop layout, and save.
6. Open your blog's public URL in a browser and test the homepage, a post, the Ask page, and the mobile layout.

### Important: turn off Tumblr's default mobile theme

Journal already includes its own responsive CSS for phones and tablets. You should **not remove or disable Journal's mobile CSS**. Instead, tell Tumblr not to replace your theme with Tumblr's separate default mobile layout:

1. In the theme customizer, open **Advanced Options**.
2. Find **Use default mobile theme**.
3. Turn that option **OFF**.
4. Save your changes.
5. Test the blog's normal URL in your phone's web browser.

This setting is separate from the CSS media queries in the theme. Keep the `@media` rules in the Journal HTML; they are what make the custom design adapt to smaller screens. The Tumblr mobile app may still display Tumblr's app interface rather than your custom theme.

## Theme customizer settings

![The Journal Theme v1.0](screenshot2.jpg)

The following settings are declared in the theme's `<head>` section and appear in Tumblr's theme customizer.

| Setting | Type | Purpose |
|---|---|---|
| Background | Color | Main page background |
| Ink | Color | Primary dark/navy theme color |
| Accent | Color | Gold accent used for buttons and details |
| Card | Color | Card and panel background |
| Body | Font | Main body typeface |
| Show sidebar | Toggle | Shows or hides the sidebar |
| Show search | Toggle | Shows or hides the sidebar search form |
| Show hero | Toggle | Shows or hides the homepage hero section |
| Hero eyebrow | Text | Small uppercase text above the hero heading |
| Hero heading | Text | Main hero headline |
| Hero description | Text | Supporting hero text |
| Hero button | Text | Hero call-to-action label |
| Hero button URL | Text | Destination for the hero call-to-action |
| Hero Background | Color | Solid hero background color |
| Use hero background image | Toggle | Enables the uploaded hero background image |
| Hero Background Image | Image | Image used when the background-image toggle is enabled |

### Hero background behavior

- With **Use hero background image** turned off, the hero should use the **Hero Background** color.
- With **Use hero background image** turned on and an image uploaded, the image is displayed with a dark overlay to help keep white text readable.

If the old background image remains visible after turning the image option off, check the `.hero` CSS rule and remove any previous hard-coded `url(...)` background. The base `.hero` rule should explicitly set the selected color and `background-image: none`; the conditional Tumblr block should be the only rule that adds the uploaded image.

## Posts and article previews

Journal supports several Tumblr post types, including text, photo, photoset, quote, link, chat, answer, audio, and video posts.

### Using Read More

For a text post that should show an introduction on the homepage and the full article only after a visitor opens the post:

1. In Tumblr, choose **Text** to create a text post.
2. Write the introduction first, followed by the rest of the article.
3. Switch the post editor from **Rich Text** to **HTML** mode. In the web editor used to test this theme, the Read More insertion control appeared in HTML mode; pressing Enter in Rich Text mode did not reveal it.
4. Place the cursor at the point where the homepage preview should stop. Make sure there is some text before the break.
5. Use Tumblr's **Read More** insertion control to add the break.
6. Save or publish the post.

**Do not put the Read More break in the theme's Edit HTML screen.** It belongs in the HTML editor for each individual post. You must add it to each post that should have a shortened preview. Posts without a break may show their full content on the homepage.

The Journal theme checks for Tumblr's `{block:More}` block and displays a **Read article →** link when the post contains a Read More break. The break controls where Tumblr cuts off the preview; the theme code controls how the continuation link looks.

## Pagination

The theme already contains Tumblr's `{block:Pagination}` markup. This provides the page-number links and **Newer / Older** navigation. You do not add pagination to an individual post, and you do not insert it in the Rich Text or HTML post editor.

To show four posts on each blog index page:

1. Open the Tumblr theme **Customize** page.
2. Expand **Advanced Options** in the customizer.
3. Find **Posts per page**.
4. Set it to `4`.
5. Save your theme.

Tumblr controls how many posts are sent to each page; the `{block:Pagination}` code in Journal displays the navigation when another page exists. To test it, make sure the blog has at least five published posts. With only four or fewer posts, there is no second page to navigate to, so pagination may not appear.

## Follow button and blog links

Use Tumblr's `{Name}` variable for the blog's Tumblr username in the Follow URL:

```html
<a class="button" href="https://www.tumblr.com/follow/{Name}">
    Follow this blog
</a>
```

This keeps the Follow link specific to the blog using the theme, including when that blog uses a custom domain. Use `{BlogURL}` for links that should navigate to the blog's own homepage or internal pages.

## Ask page

The theme can identify the Ask page's embedded Tumblr form using its iframe ID (`ask_form`). The surrounding page layout and iframe container can be styled with the theme's CSS.

Tumblr loads the actual Ask form fields inside an iframe. Theme CSS can style the iframe's outer container, but it cannot directly style the form controls inside the embedded frame.

Make sure **Asks** are enabled in the blog's Tumblr settings for the form to be available.

## Browser favicon

The theme uses Tumblr's blog avatar as the browser favicon:

```html
<link rel="shortcut icon" href="{Favicon}">
```

Changing the blog avatar in Tumblr's appearance settings changes the favicon supplied by this variable. This keeps the favicon dynamic for people who install the theme.

## Responsive layout

Journal includes its own responsive CSS breakpoints at approximately `800px` and `520px`:

- At tablet widths, the main content changes to a single-column layout and the header/navigation rearranges.
- At smaller phone widths, spacing and heading sizes are reduced and the sidebar stacks vertically.

For these styles to appear, turn **OFF** Tumblr's **Use default mobile theme** option under **Advanced Options**. This does not mean turning off the mobile CSS inside Journal. Keep the theme's `@media(max-width:800px)` and `@media(max-width:520px)` rules. Test the public blog in a mobile web browser, not only in the Tumblr app.

## Customizing the theme HTML and CSS

- **Theme options:** Located in the `<head>` section as Tumblr `<meta>` declarations.
- **Visual styles:** Located inside the `<style>` block.
- **Header and navigation:** Located in the `.masthead` and `.nav` markup.
- **Hero content:** Located inside `{block:IfShowHero}`.
- **Post templates:** Located inside `{block:Posts}`.
- **Sidebar:** Located inside `{block:IfShowSidebar}`.
- **Pagination:** Located after the posts loop in `{block:Pagination}`.
- **Footer:** Located in the `.footer` markup near the bottom of the document.

When changing a Tumblr theme option's name, update both its `<meta>` declaration and every matching Tumblr variable or conditional block that references it.

## Troubleshooting

**The custom mobile layout does not appear**

In the theme customizer, turn OFF **Use default mobile theme** under **Advanced Options**. Do not delete Journal's `@media` CSS rules. Reload the blog's public URL in a mobile browser.

**The hero image does not change or remains visible when the image toggle is off**

Remove any old hard-coded hero `background` or `background-image: url(...)` declaration. Confirm the base `.hero` CSS uses the color setting and `background-image: none`, and that the uploaded-image rule is inside the matching `{block:IfUseHeroBackgroundImage}` conditional.

**The Read article link does not appear**

Confirm that the post contains a native Tumblr Read More break and that the post template includes `{block:More}` around the link.

**Pagination does not appear**

Confirm that **Posts per page** is set to `4` under the theme customizer's **Advanced Options** and that at least five posts are published. Pagination is controlled by the theme customizer and the theme's `{block:Pagination}` markup; it is not added in the Rich Text or HTML editor for an individual post.

**The Ask form is missing**

Enable Asks in the blog settings. The form is supplied by Tumblr, not generated by the theme itself.

## Notes

- This is a Tumblr theme, not a WordPress theme or a standalone content management system.
- Tumblr controls post data, the post editor, pagination settings, and the embedded Ask form.
- The theme's HTML and CSS control the blog's presentation.
- Back up your current theme before making substantial edits.

## License

No license is specified in this README. Add a `LICENSE` file before distributing the theme if you want to grant others explicit reuse, modification, or redistribution rights.
