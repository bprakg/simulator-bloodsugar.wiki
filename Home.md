## A simulator for daily blood sugar & glycation

This is a simulator that accepts several inputs of two types, food and exercise, each with a timestamp. The output is a “graph” of blood sugar over the course of the day, and a graph of the amount of “glycation” that occurred during the day.

### Usercase diagram


![](https://github.com/bprakg/simulator-bloodsugar/blob/master/HealthIQ-simulator.jpg)

### Using the application
***

1)  This is a spring boot app with auto load on run.
2)  Visit ip:port/ to view the index page of this site.
3)  POST - /simulator - Post to simulator.  Input format is as follows
4)  GET/POST/PUT - /api/foods - get, add, amend Food index
5)  GET/POST/PUT - /api/exercisess - get, add, amend exercise index
6)  GET - simulator/querystring - Gets GI or EI values based on string.  Example query string to get exercise index for 'Bench Press' - http://127.0.0.1:8080/simulator/bench

### Building and running

***
basic build  
Run 'npm run build' from app, copy build folder entries into resources/static
mvn clean install java -jar target/*.jar  
if docker available then "mvn clean package docker:build"    
"docker run -p 8080:8080 -t healthiq/bloodsugar"    
from docker hub:   
docker run -it -p 8080:8080 -t bprakg/healthiq-bloodsugar-simulator     

http://ip:8080/simulator/

### Input-output Samples
***


[{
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
		
	###}
]

### Sample Output json is as follows 
***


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
