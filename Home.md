## A simulator for daily blood sugar & glycation

This is a simulator that accepts several inputs of two types, food and exercise, each with a timestamp. The output is a “graph” of blood sugar over the course of the day, and a graph of the amount of “glycation” that occurred during the day.

### Usercase diagram


![](https://github.com/bprakg/simulator-bloodsugar/blob/master/HealthIQ-simulator.jpg)

1)  This is a spring boot app with auto load on run.
2)  GET - <ip:port>/<context>//simulator/<String> - Gets GI or EI values based on string.
3)  POST - <ip:port>/<context>//simulator - Post to simulator.  Input format is as follows

[
	{
		"alteringEvent":"Food",
		"indexValue":80,
		"hour":11,
		"minute":15
		
	},
	
		{
		"alteringEvent":"EXERCISE",
		"indexValue":20,
		"hour":17,
		"minute":15
		
	}
]

Sample Output json is as follows

[
    {
        "simulationTime": {
            "dayOfMonth": 26,
            "dayOfWeek": "MONDAY",
            "dayOfYear": 177,
            "month": "JUNE",
            "monthValue": 6,
            "year": 2017,
            "hour": 7,
            "minute": 0,
            "nano": 0,
            "second": 0,
            "chronology": {
                "id": "ISO",
                "calendarType": "iso8601"
            }
        },
        "bloodSugar": 80,
        "glycation": 0
    },
    {
        "simulationTime": {
            "dayOfMonth": 26,
            "dayOfWeek": "MONDAY",
            "dayOfYear": 177,
            "month": "JUNE",
            "monthValue": 6,
            "year": 2017,
            "hour": 7,
            "minute": 1,
            "nano": 0,
            "second": 0,
            "chronology": {
                "id": "ISO",
                "calendarType": "iso8601"
            }
        },
        "bloodSugar": 80,
        "glycation": 0
    },
    {
        "simulationTime": {
            "dayOfMonth": 26,
            "dayOfWeek": "MONDAY",
            "dayOfYear": 177,
            "month": "JUNE",
            "monthValue": 6,
            "year": 2017,
            "hour": 7,
            "minute": 2,
            "nano": 0,
            "second": 0,
            "chronology": {
                "id": "ISO",
                "calendarType": "iso8601"
            }
        },
        "bloodSugar": 80,
        "glycation": 0
    },

