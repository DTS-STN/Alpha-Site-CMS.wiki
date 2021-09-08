# Design Doc 001 – Overriding Strapi components to address accessibility gaps

status of design doc: Draft        
Authors: Amir Hosseinpour Panahi
Reviewers: Daniel Favand

## Overview
* To override components in the CMS, we will follow the processes in Proposed Solutions below
* However, this introduces significant tech debt. 
Maintaining overrides for every component will require changes whenever Strapi updates the upstream components.

## Context
There are some issues in the Strapi admin UI that we can resolve by customizing the application.
[https://github.com/DTS-STN/Alpha-Site-CMS/wiki/Strapi-accessibility-review](https://github.com/DTS-STN/Alpha-Site-CMS/wiki/Strapi-accessibility-review)
These are categories of accessibility warnings:
* All content should be contained within page landmarks
* Colour contrast issues
* Add "aria-labels" to buttons which don't have label text
* Keyboard navigation
* Bilingual Admin UI

## Goals and Non-Goals
### Goals
* To find a solution to customize Admin Panel and apply requested modifications
* Solve accessibility gaps in the Strapi Admin UI
* Reduce technical debt

## Milestones
* Tech design
* Implementation
  * Adding aria-label to icon buttons
  * Document should have 1 main landmark
  * All page content contained by landmarks
  * Alt text of images should not be repeated as text
  * Pages should contain one level 1 heading
  * IDs used in ARIA and labels must be unique
  * Table header text must not be empty
  * No skip link
  * Elements should have sufficient colour contrast (on multiple pages)
  * Focus styles not visible
  * Focus not predictable
  * Login form error messages are not listed or focused after an error
  * Admin UI should be completely French/English bilingual
* Translation
  * Adding official French translation of messages to fr.json file to translate the page using FormatJS.
* Deployment
* Make upstream contributions
* Remove local overrides

## Proposed Solution

### Short-term solutions
Override components following Strapi guide to customize admin panel. 
There are two major patterns:
* Admin extension
The admin panel is a node_module. To extend this package you will have to create an admin folder at the root of your application. In this folder you will be able to override admin files and functions from cache folder. 

* Customize a plugins
In Strapi you can install plugins in your node_modules. This allows for easy updates and respect best practices. To customize those installed plugins you can work in the /extensions directory. It contains all the plugins' customizable files.
Some plugins will create files in these folders so you can then modify them. You can also create certain files manually to add some custom configuration.

> Extensions folder structure:
> extensions/
> **: Plugin Id
>   * admin: You can extend a plugin's admin by creating a file with the same name, doing so will override the original one.
>   * config: You can extend a plugin's configuration by adding a settings.json file with your custom configuration.
>   * models: Contains the plugin's models that you have overwritten (e.g. when you add a relation to the User model).
>   * controllers: You can extend the plugin's controllers by creating controllers with the same names and override certain methods.
>   * services: You can extend the plugin's services by creating services with the same names and override certain methods.

> To customize a plugin, any file added in my-app/extensions/<plugin-name>/admin/ will be copied and used instead of the original.
> For example, to change the top-left admin panel's color:
> 1. create a copy of the
> ./node_modules/strapi-admin/admin/src/components/LeftMenu/LeftMenuHeader folder to
> ./admin/src/components/LeftMenu/LeftMenuHeader (create these folders if they don't exist)
> 2. modify style within that copy.
> Path: ./admin/src/components/LeftMenu/LeftMenuHeader/Wrapper.js

### Long-term solutions
We have also an alternative long-term solution which is to contribute changes back to the upstream packages in Strapi and Buffet.

* Contribute to Strapi 
* RFC
Before contributing, you will probably have to create a RFC (Request For Comments) on this strapi/rfcs repo.
* CLA (Contributor License Agreement)
In order to accept your pull request, we need you to submit a CLA (Contributor License Agreement).
* Documentation
Pull requests relating to fixing documentation for the latest release should be directed towards the documentation repo.
* Bugs
Before filing a new issue, try to make sure the problem does not already exist.
* Pull Request
Before submitting your pull request make sure the following requirements are fulfilled:
  * Fork the repository and create your branch from master.
  * Run yarn setup in the repository root.
  * If you’ve fixed a bug or added code that should be tested, add the tests and then link the corresponding issue in either your commit or your PR!
  * Ensure the test suites are passing:
     * yarn test:unit
     * yarn test:front
  * Make sure your code lints (yarn lint).

* Contribution Prerequisites
     * You have Node at >= v10 and <= v14 and Yarn at v1.2.0+.
     * You are familiar with Git.

Links: 
* [Contribute to Strapi](https://web3.lgs.com/extender_upgrade.htmlhttps:/github.com/strapi/strapi/blob/master/CONTRIBUTING.md)
* [Guide for Contributing to Open Source Software ](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/open-source-software/guide-for-contributing-to-open-source-software.html)

## Testability, Monitoring and Alerting
To test accessibility warnings, we can use Chrome Screen reader extension. It is a showcase of a fully featured screen reader for the web built using only web technologies such as html and javascript.  This extension specifically works within the Chrome browser to read content aloud.
* Axe testing
Axe is an accessibility testing engine for websites and other HTML-based user interfaces. It's fast, secure, lightweight, and was built to seamlessly integrate with any existing test environment.
[https://www.deque.com/axe/](https://www.deque.com/axe/)  
* ChromeVox on Chrome OS 
* VoiceOver on Mac
* JAWS, NVDA or Narrator on Windows

## Open Questions
* We are working on getting permission to push code upstream. Timeline TBD.

## Issue-specific notes:
### Adding aria-label to IconButtons: override files to admin and extensions folders.

***
**Settings -> PERMISSIONS -> Roles**

Alpha-Site-CMS\admin\src\components\Roles\RoleList\RoleRow.js

**Solution**: Import customized IconLinks 

***

Adding translatable parameter:
Alpha-Site-CMS\admin\src\containers\Roles\ListPage\index.js

**Settings -> PERMISSIONS -> Users**

Alpha-Site-CMS\admin\src\components\Users\List\index.js

**Solution**: Use CustomFontAwesomeIcon instead if FontAwesomeIcon

***

**Settings -> USERS & PERMISSIONS PLUGIN -> Roles**

Alpha-Site-CMS\extensions\users-permissions\admin\src\components\Roles\RoleRow\index.js

**Solution**: Import customized IconLinks 

Adding translatable parameter:

Alpha-Site-CMS\extensions\users-permissions\admin\src\containers\Roles\ListPage\index.js

***

**Settings -> USERS & PERMISSIONS PLUGIN -> Providers**

**Settings -> USERS & PERMISSIONS PLUGIN -> Email Templates**

Alpha-Site-CMS\extensions\users-permissions\admin\src\components\ListRow\index.js

Alpha-Site-CMS\extensions\users-permissions\admin\src\containers\Providers\index.js

Alpha-Site-CMS\extensions\users-permissions\admin\src\containers\EmailTemplates\index.js

**Solution**: Import customized IconLinks 

***

**Plugins -> Content-Types Builder -> Components -> Collection Types**

**Plugins -> Content-Types Builder -> Components -> Page-Elements**

Alpha-Site-CMS\extensions\content-type-builder\admin\src\components\ListRow\index.js

***

**Collection Types**

Modify IconLinks component link and add translatable parameter:

Alpha-Site-CMS\extensions\content-manager\admin\src\components\CustomTable\Row\index.js


***










