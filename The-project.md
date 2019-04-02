# What is this?
This project works as security patch finder for the currently supported versions of the Debian GNU/Linux distribution.
\n
Currently it works by analyzing a list of CVE entries, compiled by the Debian Security team(found [here](https://salsa.debian.org/security-tracker-team/security-tracker/blob/master/data/CVE/list)) and then querying the [security tracker](https://security-tracker.debian.org/tracker/) for all relevant CVE entries based on the search parameters. After collecting any link found at the vulnerability entry notes, a web crawler visits each link to determine if it contains a patch and if so, it marks it as such. Once all the patch links are marked, the user is asked if he wishes to download the collected patches.
