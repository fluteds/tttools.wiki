<p align="center">
  <img src="https://s3.amazonaws.com/assets.turntable.fm/images/index/logo.png"/>
  <br>
  <br><b>turntable tools & scripts</b>
  <br>a collection of created styles 
  <br>and scripts for turntable.fm</br>
</p>

[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://GitHub.com/fluteds/turntable-styles/graphs/commit-activity) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com) [![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/)

## What is this?

This repo contains community made styles such as themes and additional addons for turntable.fm. 

Each contibution is greatly appreciated! Check out [Contributing](#contributing) for more information on how to contribute.

## Usage

The collection of themes and addons are designed to be used with [Stylus](https://github.com/stylus/stylus) or [turnStyles](https://github.com/pixelcrisis/turnstyles).

### Installing with Stylus

- Install [Stylus for Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/), [Chrome](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne), [Opera](https://addons.opera.com/en-gb/extensions/details/stylus/) or [Cascadea for Safari](https://cascadea.app/).
- Open the raw file of the theme you want by clicking `Raw`
- Follow the Stylus popup instructions to install

### Installing with turnStyles

- Install turnStyles on either [Chrome](https://chrome.google.com/webstore/detail/turntable-tweaks/pmlkackfnbbnjfejpddpakallilkbdme), [Firefox](https://addons.mozilla.org/en-US/firefox/addon/turnstyles-for-turntable-fm/) or as a [Stable Bookmarklet](https://ts.pixelcrisis.co/)
- Open the extension interface by clicking on the top turntable.fm bar
- Paste the `Raw` CSS into the `Custom CSS` box option
- Click `Save and Apply Styles`

## Contributing

Since this repo is open sourced and community driven. Pull requests and issues are highly reccommended!

### How to Submit Themes

Submitting can be as easy as opening a pull request or submitting an issue with the correct template. So far there are two methods for submitting.

#### Method One

- Fork the repo
- Add your theme/addon files
- Open a [pull request](http://makeapullrequest.com)

#### Method Two

- [Open an issue](https://github.com/fluteds/ttScripts/issues/)
- Link the source of your theme/addon
- Paste the theme/addon code in `Code Blocks`

## Syncing

For keeping your fork up to date I reccommend using [wei/pull](https://github.com/wei/pull). The app can manually and automatically update your forks if you're not used to or can't do `git` command lines.

- Go to <img src="https://prod.download/pull-18h-svg" valign="bottom"/> [Pull app](https://github.com/apps/pull)
- Select `Install`
- Select `Only select repositories`
- Open the drop-down list selection and select `ttScripts`
- Click `Install`
- Finish installation

For checking installation and manually updating your fork

- Go to `https://pull.git.ci/check/${owner}/ttScripts` Replace `${owner}` with your GitHub username
- Check the status message, if it says `Success` you're all set up and the fork will now sync

Note: remove [pull.yml](/.github/pull.yml) if you want to manually sync with `Pull App` and the url mentioned above. The app is set to merge changes not hardreset so you don't need to worry about the app resetting your changes.

The program will automatically synchronize and update within ~3 hours when there is an update in the upstream branch.

## Credit & Formatting

When submitting a theme, you must put a CSS or Javascript meta comment before the code stating who made the theme and include update urls. This is needed for users who decide to use Stylus and Tampermonkey.

**CSS Meta for Stylus**
<br>Note: Save your file as `.user.css`

```css
/* ==UserStyle==
@name         Name of Theme
@version      1.0.0
@description  Description of Theme
@namespace    https://github.com/fluteds
@author       Your Name
@homepageURL  https://github.com/fluteds/ttScripts
@supportURL   https://github.com/fluteds/ttScripts/issues/
@match        https://turntable.fm/*
@updateURL    https://raw.githubusercontent.com/fluteds/ttscripts/link-to-your-theme
==/UserStyle== */

/* Your CSS styling */
body::before {
    content: "Hello World";
}
```

**Javascript Meta for Tampermonkey**
<br>For submitting a Javascript addon use the following code block.
<br>Note: Save your file as `.user.js`

```js
// ==UserScript==
// @name         Name of Addon
// @namespace    http://tampermonkey.net/
// @version      1.0.0
// @description  Description of Addon
// @author       Your name
// @match        https://turntable.fm/*
// @updateURL    https://raw.githubusercontent.com/fluteds/ttscripts/link-to-addon
// @grant        none
// ==/UserScript==

// Your script
console.log('Hello World');
```
