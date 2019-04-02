# What's this?
This project works as security patch finder for the currently supported versions of the Debian GNU/Linux distribution.

Currently it works by analyzing a list of CVE entries, compiled by the Debian Security team(found [here](https://salsa.debian.org/security-tracker-team/security-tracker/blob/master/data/CVE/list)) and then querying the [security tracker](https://security-tracker.debian.org/tracker/) for all relevant CVE entries based on the search parameters.

 After collecting any link found at the vulnerability entry notes, a web crawler visits each link to determine if it contains a patch and if so, it marks it as such. Once all the patch links are marked, the user is asked if he wishes to download the collected patches.

***

## Supported links
Currently the crawler can successfully crawl and locate patches for the following page types:
* Github Commits
* Github Issues
* Gitlab Commits
* git.XXX Pages
* bugs.XXX Pages

Unfortunately, I haven't found a way to actually access gitlab issues, as the MechanicalSoup library is not made to trigger JS events that will uncover the commit history on those pages and switching over to Selenium would require a full rework of the codebase with questionably better results. 

***

## Usage
Currently the user can make a full year search for a specific Debian version. Both parameters are required.

`patch-finder.py -y <year_to_search_CVE_entries_for> -d <distro version>`

The currently supported versions by the Security Team are jessie, stretch, buster and sid.

The eligible years to make a CVE search for are 1999 to present.
