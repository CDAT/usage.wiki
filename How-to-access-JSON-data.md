Aggregate log data is publicly available. More specific log data is restricted to authenticated users.

Bolded entries have been updated to count the relevant statistic (in pretty much every case, it counts by Machine).
Non-Bolded entries have not been updated yet, so they show the total number of LogEvents.

* **Country: Number of unique Machines with IP's from a country**
* **Platform: Number of unique Machines using that platform**
* **Platform Detailed: Number of unique Machines using that platform**
* **Source Detailed: Number of unique Machines running that version of the software**
* Source: Number of LogEvents from that Source
* Domain: Number of LogEvents from that Domain

# Public API
You do not need to be logged-in to use any of these.

## Countries:
#### Normal:
["2 letter country code", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/country/`

    {   "countries": 
        [   ["US", 191], 
            ["DE", 1]
        ]
    }
 

#### Last 3 days:  
["2 letter country code", count]

`uv-cdat.llnl.gov/UVCDATUsage/log/json/country/?days=3`

    {   "countries": 
        [   ["US", 41], 
            ["DE", 1]
        ]
    }



## Domains:
#### Normal:
["domain name", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/domain/`

    {   "domains": 
        [   ["sbcglobal.net", 2], 
            ["llnl.gov", 48], 
            ["terradue.com", 1], 
            ["lanl.gov", 24], 
            ["twtelecom.net", 117]
        ]
    }


#### Last 1 day:
["domain name", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/domain/?days=1`

    {   "domains": 
        [   ["twtelecom.net", 79], 
            ["llnl.gov", 13], 
            ["lanl.gov", 12], 
            ["terradue.com", 1]
        ]
    }



## Platforms:
#### Normal:
["operating system", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/platform/`

    {   "platforms": 
        [   ["Darwin", 50], 
            ["Linux", 155]
        ]
    }

#### Last 2 days:
["operating system", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/platform/?days=2`

    {   "platforms": 
        [   ["Linux", 15], 
            ["Darwin", 20]
        ]
    }

#### Detailed:
["operating system", "operating system version", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/platform/details/`

    {   "detailedPlatforms": 
        [   ["Darwin", "11.4.2", 26], 
            ["Darwin", "12.3.0", 2], 
            ["Linux", "2.6.32-358.2.1.e", 25], 
            ["Linux", "3.2.0-40-generic", 1], 
            ["Darwin", "10.8.0", 22], 
            ["Linux", "2.6.32-279.9.1.e", 26], 
            ["Linux", "3.3.4-1-ARCH", 103]
        ]
    }

#### Last 1 day (detailed):
["operating system", "operating system version", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/platform/details/?days=1`

    {   "detailedPlatforms": 
        [   ["Linux", "3.3.4-1-ARCH", 65], 
            ["Linux", "2.6.32-279.9.1.e", 13], 
            ["Linux", "2.6.32-358.2.1.e", 13], 
            ["Darwin", "11.4.2", 26], 
            ["Linux", "3.2.0-40-generic", 1]
        ]
    }

## Sources:
Note: the "Detailed" views now count by unique machines that have used that version. The "Normal" views still count by each LogEvent from a source, and should therefore not be used.
#### Detailed:
["source name", "source version", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/source/details/`

    {   "detailedSources": 
        [   ["CDAT", "1.3.0", 449], 
            ["UV-CDAT", "1.3.0", 339], 
            ["CMAKE", "abae1ecebdd89749a48be604548d49092cdafc1b", 22], 
            ["CMAKE", "7ca090681a86f6c849cfc3d8f3fd772146c8fe86", 11], 
            ["CMAKE", "b4bc2825f48da4fa420d5f46ad7810f9ec4b0b23", 29]
        ]
    }

#### Last 2 days (detailed):
["source name", "source version", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/source/details/?days=2`

    {   "detailedSources": 
        [   ["CDAT", "1.3.0", 180], 
            ["UV-CDAT", "1.3.0", 127], 
            ["CMAKE", "abae1ecebdd89749a48be604548d49092cdafc1b", 7], 
            ["CMAKE", "b4bc2825f48da4fa420d5f46ad7810f9ec4b0b23", 15], 
            ["CMAKE", "7ca090681a86f6c849cfc3d8f3fd772146c8fe86", 1]
        ]
    }

#### Date range (detailed):
Notes:

* This option is over-ridden by `?days`. Do not try specifying both `?days=<num>` and `?startdate=<num>&enddate=<num>`
* `startdate` is optional. If left out, it will default to a time about 300 years ago.
* `enddate` is optional. If left out, it will default to tomorrow.
 
Format: ["source name", "source version", count]

Between 8:00am June 6th, 2013 and 9:00pm June 8th, 2013:
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/source/details/?startdate=201306060800&enddate=201306082100`  
Where each date takes the form: `YYYYMMDDhhmm` (Year, month, day, hour, minute)

    {   "detailedSources": 
        [   ["CDAT", "1.3.0", 27], 
            ["UV-CDAT", "1.3.0", 250], 
            ["CMAKE", "abae1ecebdd89749a48be604548d49092cdafc1b", 4], 
            ["CMAKE", "b4bc2825f48da4fa420d5f46ad7810f9ec4b0b23", 1]  
        ]
    }

#### Normal: (deprecated. You probably want to use the detailed view instead, as it counts things properly)
["source name", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/source/`

    {   "sources": 
        [   ["CDAT", 98], 
            ["UV-CDAT", 92], 
            ["CMAKE", 16]
        ]
    }

#### Last 4 days:(deprecated. You probably want to use the detailed view instead, as it counts things properly)
["source name", count]

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/source/?days=4`

    {   "sources": 
        [   ["CDAT", 98], 
            ["UV-CDAT", 92], 
            ["CMAKE", 16]
        ]
    }


# Private API
You must be logged-in to access this data. If you are not authenticated, you will get a 404.

## 200 Most Recent Log Events
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/eventlist/`

    {   "logs":
        [   {   "domain": "llnl.gov", 
                "source": "CDAT v1.3.0", 
                "platform": "Linux v2.6.32-279.9.1.e", 
                "location": "Livermore, US", 
                "date": "2013-04-29 15:03:05", 
                "action": "genutil.StringConstructor"
            }, {
                "domain": "llnl.gov", 
                "source": "CDAT v1.3.0", 
                "platform": "Linux v2.6.32-279.9.1.e", 
                "location": "Livermore, US", 
                "date": "2013-04-29 15:03:04", 
                "action": "genutil"
            }
        ]
    }

## 100 Most Recent Error Events
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/errorlist/`

    {   "errors":
        [   {   
                "stacktrace": "Traceback (most recent call last):\n  File \"/export/fedorthurman1/uvcdat/2012-02-20/vistrails/vistrails/uvcdat.py\", line 83, in <module> -----TRUNCATED FOR BREVITY-----, 
                "domain": "llnl.gov", 
                "description": "Testing and stuff", 
                "source": "Testing v1.0", 
                "executionlog": "manage.py shell", 
                "usercomments": "I'm performing a test.", 
                "platform": "Linux v2.6.18-128.el5", 
                "location": "Livermore, US", 
                "date": "2013-04-29 17:10:28", 
                "id": 1, 
                "severity": "DEBUG"
            }, {
                "stacktrace": "pretend this is another stacktrace",
                "domain": "llnl.gov", 
                "description": "HTTP 400 Invalid Request", 
                "source": "UV-CDAT v1.3.0", 
                "executionlog": "", 
                "usercomments": "I'm performing another test.", 
                "platform": "Linux v2.6.18-128.el5", 
                "location": "Livermore, US", 
                "date": "2013-04-29 17:12:03", 
                "id": 2, 
                "severity": "FATAL"
            }
        ]
    }