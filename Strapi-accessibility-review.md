Strapi a11y problems

Blurb about Strapi

Blurb about the assessment

Let’s do it

### Login page

https://alphasite-admin.dts-stn.com/auth/login

All issues: 14.

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text       | 1  |   It's the little "eye" icon in the password field.           |  It should have a label that says "Show password" or something   |  XS        |
| Elements must have sufficient colour contrast   | 3  | The validation text is red text on white and the log in button is white text on blue. Both are too low contrast.    |  Darker red and maybe bold font for the validation messages. Darker blue for the login button.    |   XS       |
| Page must have means to bypass repeated blocks   |   1 |  There's no "skip" link on the page           |  We don't need to fix this. The login page doesn't have repeated blocks.    |   N/A       |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>`.   |  XS      |
|   Page should contain a level-one heading  |  1 |   There's no `<h1>` on the page.          | Let's add an `<h1>`. We can potentially hide it so that it only shows up for screen readers.    |  S        |
|  All page content should be contained by landmarks   |  7 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  Let's put everything in a `<main>`.   |     XS     |







































































