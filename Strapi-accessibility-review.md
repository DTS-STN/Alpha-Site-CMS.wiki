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


### "Experiments" page

Note that these are called "Projects" now on the alpha site, but (at the time of writing) are "Experiments" in Strapi.

https://alphasite-admin.dts-stn.com/plugins/content-manager/collectionType/application::experiment.experiment?page=1&pageSize=10&_sort=ExperimentTitle_EN:ASC (link only works if logged in)

All issues: 87.

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text   |  12 |  Same 2 buttons as on the dashboard. But also there are 3 icon-buttons being used for each "experiment" (edit, copy, delete).         |  We should add labels to see these buttons.     |  S  |
| Elements must have sufficient colour contrast   | 19 |  There are several clusters of text here: dark text in the side menu, and low contrast (grey on white, green on green) on the page.       |  Adjust the CSS so that we have high-contrast colours for text.    |  M   |
| IDs used in ARIA and labels must be unique |  2  | For the individual entries, there is a checkbox input for bulk actions (check 3, delete them all).  |  We need to update the markup that generates the rows to add IDs  |  S/M  |
| id attribute value must be unique |   1 | There is a "settings" dropdown that controls the display of the experiments, and it is using a non-unique ID.  |  Change the ID for the "settings" dropdown.   |  XS  |
|  Links must have discernible text  |   2 |  This is similar to the "buttons" issue. The logo at the top is a background image, not text, and there are 2 chevrons used to paginate that need a text label.  | We should add a label to the logo and the pagination buttons.    |   XS      |
| Table header text must not be empty | 2   | The table layout that shows all the individual items is missing a couple of headers.   | We should put in these headers for screen reader users but hide them from the interface.   |  XS  |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>` and `<nav>` for the sidebar.   |  XS      |
|  All page content should be contained by landmarks   |  47 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  We should move all the non-sidebar content into a `<main>`.   |     XS     |

### Page for 1 "Experiment"

Note that these are called "Projects" now on the alpha site, but (at the time of writing) are "Experiments" in Strapi.

https://alphasite-admin.dts-stn.com/plugins/content-manager/collectionType/application::experiment.experiment/1 (link only works if logged in)

All issues: 48.

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text   |  2 |  There are 2 buttons, one with a magnifying glass (search) and one with a question mark (help/getting started).        |  We should add labels to see these buttons.     |    XS     |
| Elements must have sufficient colour contrast   | 14 |  There are several clusters of text here: dark text in the side menu, and low contrast (grey on white, green on green) on the page.       |  Adjust the CSS so that we have high-contrast colours for text.    |  M   |
|  Links must have discernible text  |   1 |  This is similar to the "buttons" issue. The logo at the top is a background image, not text.  | We should add a label to the logo.     |   XS      |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>` and `<nav>` for the sidebar.   |  XS      |
|  All page content should be contained by landmarks   |  30 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  We should move all the non-sidebar content into a `<main>`.   |     XS     |






























































