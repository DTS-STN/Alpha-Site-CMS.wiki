Author: [Paul Craig](http://github.com/pcraig3)

## Introduction

Strapi is an open-source, free-to-use headless JavaScript Content Management System (CMS) that enables content-rich experiences to be created, managed and exposed to any digital product, channel or device.

Using Strapi as the CMS for the Service Canada Labs site is a low-risk opportunity to enable true agile experimentation within BDM, and more generally at ESDC. The SC Labs site is a standalone product with a dedicated team, and the team’s preference is to implement a cloud-native architecture that includes Strapi as an open-source, self-managed CMS. In the case of Strapi, DECD is taking a truly agile approach by gaining experience with promising new software in a low-risk setting.

### Strapi accessibility audit

An ADAM / ITAM accessibility audit performed by ESDC found that Strapi is not accessible out-of-the-box. In particular, issues raised were related to colour contrast, broken or missing aria attributes, and confusing focus styles. 

> Default text and user interface components colours are very low contrast, and thus could be constantly misread are missed entirely by low vision users. At worse, it can give some users pain and headaches. 

> This web application was apparently not constructed for blind users in mind. Aria attributes are broken, the focus is unpredictable, etc. 

> Failing to provide an adequate and predictable focus order makes is so that keyboard-only users with mobility and dexterity problems will have trouble using this application. 

Ultimately, Strapi failed the accessibility review, with the verdict that "the use of this product at ESDC will affect employees who need assistive technologies, have mobility / dexterity problems or have cognitive issues."

### Remediation plan

Since Strapi is an open-source product, we are able to modify the interface and fix many, if not all, of the identified issues. Scanning a variety of the commonly-used pages with the [deque axe](https://www.deque.com/axe/) tool finds many of the same categories of violations that were identified by the Strapi audit. 

The large number of violations and warnings identified are in many cases to do with multiple instances of the same error being identified, sometimes multiple times on the same page, other times across different pages. 

The list of issues below identify the issues that are being flagged, describes where they occur on the page, how to address them, and then makes a size estimate of how hard it would be to fix. (Note: getting familiarized with Strapi's markup and how the code is organized is not accounted for in the size estimates, only the difficulty of fixing the specific issues themselves.)

What we can see is that many of the issues are fairly small, and with a dedicated amount of time to spend on this (6-8 sprints), Strapi's accessibility would be significantly improved. 

Here is a more detailed remediation plan: [Strapi remediation plan](https://014gc.sharepoint.com/:w:/s/DECD/Eez_IQotx4hKnUsvQAfv0pMBb10F3IiOlY-ny4WqSrAOag?e=iHsjLo) 
(Note: must be an ESDC employee to access.) 


## Accessibility issues identified by axe

Note: Size estimates are based on T-shirt sizing, where:

- `L`: Large: it should take a few days to a week to fix this
- `M`: Medium: it should take a day or two to fix this
- `S`: Small: it should take half a day/most of a day to fix this
- `XS`: Extra-small: it should take 90 minutes or less to fix this

### Login page

https://alphasite-admin.dts-stn.com/auth/login

**Total: 14**

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text       | 1  |   It's the little "eye" icon in the password field.           |  We should add a label that says "Show password" or something   |  XS        |
| Elements must have sufficient colour contrast   | 3  | The validation text is red text on white and the log in button is white text on blue. Both are too low contrast.    |  Darker red and maybe bold font for the validation messages. Darker blue for the login button.    |   S       |
| Page must have means to bypass repeated blocks   |   1 |  There's no "skip" link on the page           |  We don't need to fix this for this page, because the login page doesn't have repeated blocks.  However, we should fix this for other pages.  |   M       |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>`.   |  XS      |
|   Page should contain a level-one heading  |  1 |   There's no `<h1>` on the page.          | Let's add an `<h1>`. We can potentially hide it so that it only shows up for screen readers.    |  S        |
|  All page content should be contained by landmarks   |  7 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  Let's put everything in a `<main>`.   |     XS     |


### Dashboard page

https://alphasite-admin.dts-stn.com/ (link only works if logged in)

**Total: 39**

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text   |  2 |  There are 2 buttons, one with a magnifying glass (search) and one with a question mark (help/getting started).        |  We should add labels to see these buttons.     |    XS     |
| Elements must have sufficient colour contrast   | 8 |  Most of this is the grey-on-black text in the side menu, but there is also some grey-on white text on the dashboard.         |  Adjust the CSS so that we have high-contrast colours for text.    |  M       |
|  Links must have discernible text  |   1 |  This is similar to the "buttons" issue. The logo at the top is a background image, not text.  | We should add a label to the logo.     |   XS      |
|  Alternative text of images should not be repeated as text  |  7 | There are several corporate logos here, and the image alt text is repeated by the text beside the logos.        |  Remove the alt text.  |   XS      |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>` and `<nav>` for the sidebar.   |  XS      |
|   Page should contain a level-one heading  |  1 |   There's no `<h1>` on the page.          | Let's add an `<h1>`. We can potentially hide it so that it only shows up for screen readers.    |  S        |
|  All page content should be contained by landmarks   |  19 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  We should move all the non-sidebar content into a `<main>, and the rest into a `<header>` or `<nav>`.   |     S     |


### "Experiments" page

Note that these are called "Projects" now on the alpha site, but (at the time of writing) are "Experiments" in Strapi.

https://alphasite-admin.dts-stn.com/plugins/content-manager/collectionType/application::experiment.experiment?page=1&pageSize=10&_sort=ExperimentTitle_EN:ASC (link only works if logged in)

**Total: 87**

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text   |  12 |  Same 2 buttons as on the dashboard. But also there are 3 icon-buttons being used for each "experiment" (edit, copy, delete).         |  We should add labels to see these buttons.     |  S  |
| Elements must have sufficient colour contrast   | 19 |  There are several clusters of text here: dark text in the side menu, and low contrast (grey on white, green on green) on the page.       |  Adjust the CSS so that we have high-contrast colours for text.    |  M   |
| IDs used in ARIA and labels must be unique |  2  | For the individual entries, there is a checkbox input for bulk actions (check 3, delete them all).  |  We need to update the markup that generates the rows to add IDs  |  M  |
| id attribute value must be unique |   1 | There is a "settings" dropdown that controls the display of the experiments, and it is using a non-unique ID.  |  Change the ID for the "settings" dropdown.   |  XS  |
|  Links must have discernible text  |   2 |  This is similar to the "buttons" issue. The logo at the top is a background image, not text, and there are 2 chevrons used to paginate that need a text label.  | We should add a label to the logo and the pagination buttons.    |   XS      |
| Table header text must not be empty | 2   | The table layout that shows all the individual items is missing a couple of headers.   | We should put in these headers for screen reader users but hide them from the interface.   |  S  |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>` and `<nav>` for the sidebar.   |  XS      |
|  All page content should be contained by landmarks   |  47 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  We should move all the non-sidebar content into a `<main>, and the rest into a `<header>` or `<nav>`.   |     S |

### Page for a single "Experiment"

Note that these are called "Projects" now on the alpha site, but (at the time of writing) are "Experiments" in Strapi.

https://alphasite-admin.dts-stn.com/plugins/content-manager/collectionType/application::experiment.experiment/1 (link only works if logged in)

**Total: 48**

| Problem | # | Explanation | Fix | Size  |
|---------|---|-------------|-----|----------|
| Buttons must have discernible text   |  2 |  There are 2 buttons, one with a magnifying glass (search) and one with a question mark (help/getting started).        |  We should add labels to see these buttons.     |    XS     |
| Elements must have sufficient colour contrast   | 14 |  There are several clusters of text here: dark text in the side menu, and low contrast (grey on white, green on green) on the page.       |  Adjust the CSS so that we have high-contrast colours for text.    |  M   |
|  Links must have discernible text  |   1 |  This is similar to the "buttons" issue. The logo at the top is a background image, not text.  | We should add a label to the logo.     |   XS      |
| Document should have one main landmark    |   1 | There is no [HTML landmark element present](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html), like a `<main>`.            |  Let's add a `<main>` and `<nav>` for the sidebar.   |  XS      |
|  All page content should be contained by landmarks   |  30 |  There is no [HTML landmark element](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html) to wrap all the content.          |  We should move all the non-sidebar content into a `<main>, and the rest into a `<header>` or `<nav>`.   |     S     |






























































