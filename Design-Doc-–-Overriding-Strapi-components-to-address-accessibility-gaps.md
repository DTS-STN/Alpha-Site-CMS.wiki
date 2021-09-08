# Design Doc – Overriding Strapi components to address accessibility gaps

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






