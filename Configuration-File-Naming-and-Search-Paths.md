When running a .fbp files, Soletta searches for Flow Configuration Files (conffiles) in the following directories:

* Current directory
* Application directory, that is the folder of the .fbp that is being executed
* The directory pointed by 'PKGSYSCONFDIR', usually `/etc/soletta`.

For each directory it searches, Soletta tries to find the following files:

* `sol-flow-<board name>-<app name>.json`
* `sol-flow-<app name>.json`
* `sol-flow-<board name>.json`
* `sol-flow.json`

Search stops as soon a matching configuration file is found.