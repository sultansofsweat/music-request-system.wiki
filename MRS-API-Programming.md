To facilitate easier management of the MRS and the requests posted to it, the MRS features a secured API that can be accessed externally through supporting software, for example, the companion [Music Request Interface](http://firealarms.redbat.ca/mri).

It is important to note that the API is constantly evolving. As of this writing, it is accurate for version **2.3b1.66**.

# List of Supporting Software

[Music Request Interface](http://firealarms.redbat.ca/mri)

The [Mooler Caster Console](https://github.com/backerm3/SDP-Mooler-Caster-Console) contains a link to the API utilizing the MRI.


To have your software listed, contact me and provide a link to a page with information about your program

# API Configuration

In previous releases, API configuration was done via a separate page. This guide is being written for MRS releases that have the API configuration integrated with the main administration console. The options available are similar.

The API configuration section of the administration console appears as follows:
![API configuration section](http://firealarms.redbat.ca/mrs/wiki-images/apiconfig1.png)

There are four aspects to the API configuration:
* API enable/disable: turns the API on or off
* API ID
* API password
* API call availability: allows only selected API calls to be accessed

As of 2.3b1.66, only the enable/disable switch and the password has any meaning. Future releases will likely introduce the call availability functionality.

# API Calls Available

Calls are done by accessing pages inside the "api" subdirectory of a supporting MRS installation.

2.3b1.66 has the following calls:
* autodecline/automap/autoqueue: decline, mark as played, or queue requests respectively
* autoreq: retrieves list of requests
* autostat: retrieves status of system (requests enabled or disabled)
* autosys: enables or disables requests

## autodecline/automap/autoqueue
Inputs: autodecline and autoqueue allow submission of a comment.

Page output: these calls do not have any output and only use status codes.

## autoreq
Inputs: no additional input

Page output: requests are output with "\n" used as a separator, and "&" used to delineate details.

Additional information: the following request details are output, in order: request ID, username, request date, request, filename (blank if not set), status (0,1,2,3), comment ("None" if blank"), response ("None" if blank)

## autostat
Inputs: no additional input

Page output: the system status as "yes" or "no"

## autosys
Inputs: no additional input

Page output: the new system status as "yes" or "no"

# Status Codes

All API pages use the following status codes:
* 200-everything worked
* 403-password supplied is incorrect
* 404-API call doesn't exist or is disabled
* 410-API is not enabled
* 500-error occurred

Page output in all cases except for a 200 status code will be the MRS' "access forbidden" text. Output on a 200 status depends on the page, please check the above section for a description of each page.