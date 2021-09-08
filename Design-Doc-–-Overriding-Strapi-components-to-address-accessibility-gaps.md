# Design Doc – Overriding Strapi components to address accessibility gaps

status of design doc: Draft        
Authors: Amir Hosseinpour Panahi
Reviewers: Daniel Favand

## Overview
* To override components in the CMS, we will follow the processes in Proposed Solutions below
* However, this introduces significant tech debt. 
Maintaining overrides for every component will require changes whenever Strapi updates the upstream components.
