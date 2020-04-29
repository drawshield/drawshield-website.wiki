## Deployment Platform

The DrawShield website is intended for deployment on a Linux / Apache / MySQL / PHP (LAMP) server, although with some small adjustments to path names can also be deployed on WAMP or similar environments.

The vast majority of the files that make up the site are static HTML, there is one "card" on every page which requires an AJAX call to load additional static HTML content that is updated once per calendar day (the gallery image card). A small number of pages rely on server-side PHP, including the contact pages and the various pages that actually render shield images. Finally, all of the gallery pages rely on both PHP and a MySQL back-end database.

## Deployment File Structure

On a Linux host the source files (git repository) can be placed anywhere in a user directory (e.g. _/home/ubuntu/drawshield-website_). This is probably best as a git "bare" repository. 

The main site is expected to be served from the directory _/var/www/html_. A combined test and staging site is server from _/var/www/test_. These paths are currently hard-coded in the build files and would need to modified for other environments.

In addition, various database credentials and cron job scripts are required, which are typically located in _/var/www/etc_ but for security reasons these are not part of the git repository and must be created or obtained separately.

## Pre-requisites

For deployment (only) the following needs to be installed:

* A **LAMP **stack, as noted above, with command line PHP available in the PATH
* **Jekyll**, along with its own pre-requisites, including **bundle**
* rsync

## Build Process

The Website files are generated from the folder _source_ in the repository. Some of these files themselves are created from scripts that are provided in the _tools_ folder. It is envisaged that these subsidiary builds are carried out on a separate development system, NOT on the server. Only the final Jekyll build is run on the server.

The various build steps are controlled from the supplied _rakefile_. The typical sequence of steps is as follows:

1. rake submit - download and format gallery submissions (DEVELOPMENT SYSTEM ONLY)
2. rake update - run the subsidiary builds to generate some of the source files (DEVELOPMENT SYSTEM ONLY)
2. git commit changes and push to github (DEVELOPMENT SYSTEM ONLY)
2. (OPTIONAL - rake build and rake deploy can be run on the development system for local alpha testing)
2. pull changes from github to server git repository
3. rake build - run the Jekyll process to create the website files in _/var/www/test_
4. rake deploy - copy changed files (only) from _var/www/test_ to _/var/www/html_

Obviously, there can be a period of user / beta testing before the final deployment step.
