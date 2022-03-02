**Log Extractor -  WebAPI Project using .NET 5**

**Configuration:**

[App settings](https://drive.google.com/file/d/1wJONSGLae01n5LVoKlNBONHJRChuXKQ1)

Add “LogFiles” section to appsettings.json file that will contains full paths to files

The configuration should be injected to LogController using Dependency Injection


**Controllers:**
**HealthController**

* GET /health – returns Http Code 200

**LogsController**

* GET /logs – returns List of LogFile class

[Log file](https://drive.google.com/file/d/1o7t9bGsv5HAF0wacveI6rxl8honuDFph)

in JSON format (note, WebAPI will serialize the response automatically to JSON):

[Logs Json](https://drive.google.com/file/d/1rmBzcK-tvCrKml7K6ccP9QUIxKeVI9sN)

* GET /logs/Download - Download all log files as single file – wrap them all in ZIP archive and return a single file
 
* GET /logs/download/{id} - Download specific file by id

Instead of using full file path an id (list order) will be used

Some hints for implementation:
Loading Logs to ConfigureServices(IServiceCollection services)

[DIExample](https://drive.google.com/file/d/1rdJeugBmWGnWZ4gDia34Yx4MCWcdE_cs)


