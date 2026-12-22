## Hardyakka developer theme
Built by [mike.andrewartha.co.nz](http://mike.andrewartha.co.nz/)

## Overview
Hardyakka [see meaning](http://en.wikipedia.org/wiki/Yakka) is a HTML5 Boilerplate template for the SilverStripe CMS ([http://silverstripe.org](http://silverstripe.org)) based on a similar idea used by other CMS' to provide all the default html objects you need to start creating a SilverStripe theme.

**Requires:**
 * A [SilverStripe Installer](http://github.com/silverstripe/silverstripe-installer) base project

## Installation instructions ##
 * [Install SilverStripe](http://silverstripe.org/download) either by:
    * manual install - Run `git clone git@github.com:mandrew/hardyakka.git` in the `/themes` folder
    * install by Composer - Run `composer require mandrew/hardyakka` and the theme will be installed
 * Update /app/_config/theme.yml and change the theme name
 - '$public'
 - 'hardyakka'
 - '$default'
 * Run `composer vendor-expose` to bring in the frontend files (optional unless you are getting errors)
 * Run a ?flush=1 on localhost
You should then see a fairly barebones theme, ready to build with :)

**Note:** 
 * Favicon images are being pointed to the /ico folder via the template inside /Includes/Favicon.ss.
 * If you are going to use the style.css file then keep the blank layout.css file so the cms/layout.css styles aren't inherited into your template on a fresh install or instead rename the style.css file to layout.css so as to not cause these conflicts

**Dont forget to:**
 * Change the /ico/favicons.ico and apple touch icons
 * Update the google analytics code at the bottom of the Page.ss file

## Extend the base theme ##
I've started with [basic css styles](https://github.com/Andy-set-studio/some-nice-basic-css) but feel fre to use your own.

## Links ##

 * [SilverStripe](http://silverstripe.org/)
 * [Some nice basic CSS](https://some-nice-basic-css.netlify.app)
 * [mike.andrewartha.co.nz](http://mike.andrewartha.co.nz/)
 * [HTML5 Boilerplate](http://html5boilerplate.com/)

## TODO: ##