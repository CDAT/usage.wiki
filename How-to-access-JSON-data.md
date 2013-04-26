## Countries:
### Normal:
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/country/`

    {   "countries": 
        [   ["US", 191], 
            ["DE", 1]
        ]
    }

legend: ["2 letter country code", count]  

### Last 3 days:  
`uv-cdat.llnl.gov/UVCDATUsage/log/json/country/?days=3`

    {   "countries": 
        [   ["US", 41], 
            ["DE", 1]
        ]
    }

legend: ["2 letter country code", count]



## Domains:
### Normal:

`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/domain/`

    {   "domains": 
        [   ["sbcglobal.net", 2], 
            ["llnl.gov", 48], 
            ["terradue.com", 1], 
            ["lanl.gov", 24], 
            ["twtelecom.net", 117]
        ]
    }

legend: ["domain name", count]

### Last 1 day:
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/domain/?days=1`

    {   "domains": 
        [   ["twtelecom.net", 79], 
            ["llnl.gov", 13], 
            ["lanl.gov", 12], 
            ["terradue.com", 1]
        ]
    }



## Platforms:
### Normal:
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/platform/`

    {   "platforms": 
        [   ["Darwin", 50], 
            ["Linux", 155]
        ]
    }

### Last 2 days:
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/platform/?days=2`

    {   "platforms": 
        [   ["Linux", 15], 
            ["Darwin", 20]
        ]
    }

### Detailed:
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

### Last 1 day (detailed):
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
### Normal:
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/source/`

    {   "sources": 
        [   ["CDAT", 98], 
            ["UV-CDAT", 92], 
            ["CMAKE", 16]
        ]
    }

### Last 4 days:
`http://uv-cdat.llnl.gov/UVCDATUsage/log/json/source/?days=4`
    {   "sources": 
        [   ["CDAT", 98], 
            ["UV-CDAT", 92], 
            ["CMAKE", 16]
        ]
    }