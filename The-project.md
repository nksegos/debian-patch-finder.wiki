## Technicalities
The project is written in Python 3 and it specifically was designed and tested on Python 3.5 .
There are also 2 dependencies on non-vanilla libraries.Specifically:
* MechanicalSoup
* wget

Both can be installed easily with `pip install <library_name>`.

***

## Abstract rundown of codebase
On each execution, the script downloads the cve list to ensure it's up to date, while deleting previous versions.

Once the user confirms that the search parameters are correct, the cve list will be scanned for entries matching the search criteria. 'REJECTED','DISPUTED' and 'NOT-FOR-US' entries are ommited from the vulnerability list, while 'TODO' and 'RESERVED' entries are written in to a file specifying they should be rechecked.

Once the relevant entried are collected, a web crawler, will check if there's a secutiry tracker entry for each cve in the list. If the entry exists, the page will be searched to determine if the package in question has been fixed in the upstream source or it is still vulnerable and should be patched. If the package is fixed, it's appended to the fixed-from-source list and the crawler moves over to the next entry. If it is listed as vulnerable, the crawler will collect any and all links found in the notes section, and will visit each one of them to determine if they contain a patch and if yes, append the CVE number, the package name(and version) and the patch link to the patches list.

Once all entries are analyzed, the user is asked if he wishes to download the patches collected.