Please note that you will get a 404 if you do not POST _all_ of the required information for the type of log event you are trying to submit. Required information is denoted by a * below. That means you should POST exactly 7 things for a normal log event and _at least_ 6 for an error event. If a particular piece of data is not present, submit an empty string instead.

## Logging normal events
(for testing purposes, http://uvcdat.llnl.gov/UVCDATUsage/log/debug will provide a form where you can POST this information. If you get a 404, make sure `Debug = True` in your `live/settings.py`. Please note that `Debug = False` on the production server, so you will have to run the project locally if you wish to use the debug pages.)

POST the following to `http://uvcdat.llnl.gov/UVCDATUsage/log/add/`
* **platform***
 * eg "Linux"
 * max length: 30 characters
* **platform_version***
 * eg "2.6.32-358.el6.x86_64"
 * max length: 10 characters
* **source***
 * eg "UV-CDAT"
 * max length: 12 characters
* **source_version***
 * eg "1.2.0"
 * max length: 10 characters
* **action***
 * eg "started UV-CDAT"
 * max length: 36 characters
* **hashed_username***
 * SHA-1 hash of the username
 * 40 characters
* **hashed_hostname***
 * SHA-1 hash of the hostname
 * 40 characters
* **sleep**
 * OPTIONAL (Defaults to 30 minutes if unspecified.)
 * The number of minutes for which duplicate requests should be ignored.
 * A duplicate request is defined as one where the `user`, `machine`, `netInfo`, `source`, and `action` are all the same.
 * To clarify,`sleep` applies to the current log event. This means when you log an event with `sleep=5`, it will look back in time 5 minutes for any identical log events before writing to the DB.
 * Can be set to 0 to force the event to be recorded, regardless of recent identical events.

(* = required parameter. If you forget one of these, you'll get a 404.)

## Logging errors
(for testing purposes, `http://uvcdat.llnl.gov/UVCDATUsage/log/debugerr` will provide a form where you can POST this information. If you get a 404, make sure `Debug = True` in your `live/settings.py`. Please note that `Debug = False` on the production server, so you will have to run the project locally if you wish to use the debug pages.)

POST the following to `http://uvcdat.llnl.gov/UVCDATUsage/log/add/error/`
* **platform***
 * eg "Linux"
 * max length: 30 characters
* **platform_version***
 * eg "2.6.32-358.el6.x86_64"
 * max length: 10 characters
* **source***
 * eg "UV-CDAT"
 * max length: 12 characters
* **source_version***
 * eg "1.2.0"
 * max length: 10 characters
* **hashed_username***
 * SHA-1 hash of the username
 * 40 characters
* **hashed_hostname***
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
* **sleep**
 * OPTIONAL (Defaults to 30 minutes if unspecified.)
 * The number of minutes for which duplicate requests should be ignored.
 * A duplicate request is defined as one where the `user`, `machine`, `netInfo`, `source`, and `action` are all the same.
 * To clarify,`sleep` applies to the current log event. This means when you log an event with `sleep=5`, it will look back in time 5 minutes for any identical log events before writing to the DB.
 * Can be set to 0 to force the event to be recorded, regardless of recent identical events.

(* = required parameter. If you forget one of these, you'll get a 404.)


## Python example

Logging a normal action:

    >>> import hashlib
    >>> import os
    >>> import platform # platform.uname() is more portable than os.uname(), or so I've been told
    >>> import urllib   # because urllib2 doesn't have a urlencode()
    >>> import urllib2
    >>>
    >>> # Create a dictionary with all 7 required pieces of information...
    >>> data = {}
    >>> data['platform'] = platform.uname()[0]
    >>> data['platform_version'] = platform.uname()[2]
    >>> data['hashed_hostname'] = hashlib.sha1(platform.uname()[1]).hexdigest()
    >>> data['hashed_username'] = hashlib.sha1(os.getlogin()).hexdigest()
    >>> data['suruce'] = 'UV-CDAT'
    >>> data['source_version'] = '1.2.0'
    >>> data['action'] = 'testing'
    >>>
    >>> # Let's look at our data now...
    >>> data
    {'source': 'UV-CDAT', 'hashed_hostname': 'a5476d50e2c3f73ff3f289918d27774df46dd3ec', 'platform_version': '2.6.32-358.el6.x86_64', 'platform': 'Linux', 'hashed_username': 'bbd6122c60d8cc71b1d1fd89602c6bd57df72750', 'source_version': '1.2.0', 'action': 'testing'}
    >>>
    >>> # looks good, let's POST it to the server
    >>> result = urllib2.urlopen("http://127.0.0.1:8000/log/add/", urllib.urlencode(data))
    >>>
    >>> # let's see if it worked
    >>> result.code == 200
    True
    >>>
    >>> # 200 == success, so we know it worked.