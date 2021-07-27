Blurb about Strapi

Blurb about the assessment

Let’s do it

### Login page

https://alphasite-admin.dts-stn.com/auth/login

All issues: 14.

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text       | 1  |   It's the little "eye" icon in the password field.           |  We should add a label that says "Show password" or something   |  XS        |
| Elements must have sufficient colour contrast   | 3  | The validation text is red text on white and the log in button is white text on blue. Both are too low contrast.    |  Darker red and maybe bold font for the validation messages. Darker blue for the login button.    |   XS       |
| Page must have means to bypass repeated blocks   |   1 |  There's no "skip" link on the page           |  We don't need to fix this. The login page doesn't have repeated blocks.    |   N/A       |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>`.   |  XS      |
|   Page should contain a level-one heading  |  1 |   There's no `<h1>` on the page.          | Let's add an `<h1>`. We can potentially hide it so that it only shows up for screen readers.    |  S        |
|  All page content should be contained by landmarks   |  7 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  Let's put everything in a `<main>`.   |     XS     |

For this page, there isn't a whole lot of work to do, but we do need to be able to adjust the markup (add more elements), as well as change the CSS (to change some colours). Getting familiar with how to override the Strapi UI will take most of the work. The fixes themselves are all pretty small once we've done that.

### Dashboard page

https://alphasite-admin.dts-stn.com/ (link only works if logged in)

All issues: 39.

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text   |  2 |  There are 2 buttons, one with a magnifying glass (search) and one with a question mark (help/getting started).        |  We should add labels to see these buttons.     |    XS     |
| Elements must have sufficient colour contrast   | 8 |  Most of this is the grey-on-black text in the side menu, but there is also some grey-on white text on the dashboard.         |  Adjust the CSS so that we have high-contrast colours for text.    |  XS       |
|  Links must have discernible text  |   1 |  This is similar to the "buttons" issue. The logo at the top is a background image, not text.  | We should add a label to the logo.     |   XS      |
|  Alternative text of images should not be repeated as text  |  7 | There are several corporate logos here, and the image alt text is repeated by the text beside the logos.        |  Remove the alt text.  |   XS      |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>` and `<nav>` for the sidebar.   |  XS      |
|   Page should contain a level-one heading  |  1 |   There's no `<h1>` on the page.          | Let's add an `<h1>`. We can potentially hide it so that it only shows up for screen readers.    |  S        |
|  All page content should be contained by landmarks   |  19 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  We should move all the non-sidebar content into a `<main>`.   |     XS     |


































































