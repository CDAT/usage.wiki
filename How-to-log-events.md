## Logging normal events
(for testing purposes, **`<serverAddress>/log/debug`** will provide a form where you can POST this information)

POST the following to **`<serverAddress>/log/add/`**
* **platform**
 * eg "Linux"
 * max length: 30 characters
* **platform_version**
 * eg "2.6.32-358.el6.x86_64"
 * max length: 10 characters
* **source**
 * eg "UV-CDAT"
 * max length: 12 characters
* **source_version**
 * eg "1.2.0"
 * max length: 10 characters
* **action**
 * eg "started UV-CDAT"
 * max length: 36 characters
* **hashed_username**
 * SHA-1 hash of the username
 * 40 characters
* **hashed_hostname**
 * SHA-1 hash of the hostname
 * 40 characters

## Logging errors
(for testing purposes, **`<serverAddress>/log/debugerr`** will provide a form where you can POST this information)

POST the following to **`<serverAddress>/log/error/`**
* **platform**
 * eg "Linux"
 * max length: 30 characters
* **platform_version**
 * eg "2.6.32-358.el6.x86_64"
 * max length: 10 characters
* **source**
 * eg "UV-CDAT"
 * max length: 12 characters
* **source_version**
 * eg "1.2.0"
 * max length: 10 characters
* **hashed_username**
 * SHA-1 hash of the username
 * 40 characters
* **hashed_hostname**
 * SHA-1 hash of the hostname
 * 40 characters
* **description**
 * eg "Could not load libexample"
 * max length: no limit
* **severity**
 * eg "FATAL"
 * max length: 10 characters
 * note: severity will always be converted into all caps before being stored
 * ERROR and FATAL severity errors should always be logged. I'm not sure if you want to log the others (DEBUG, INFO, and WARNING) but it is possible without making any changes.
* **stack_trace**
 * max length: no limit
* **comments**
 * the user's comments (optional)
 * max length: no limit
* **execution_log**
 * max length: no limit