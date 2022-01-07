# PowerConsumption
## Pre-Requisites
### 1. Install and test python Suntime library
Simple sunset and sunrise time calculation python library.

Installation: `pip3 install suntime`

Test Library:
```python
from datetime import datetime, timezone
from suntime import Sun, SunTimeException

latitude = 51.058132448003946
longitude = 8.11301916334668

sun = Sun(latitude, longitude)

# Get today's sunrise and sunset in UTC
today_sr = sun.get_sunrise_time().astimezone()
today_ss = sun.get_sunset_time().astimezone()
curr_time = datetime.now().astimezone()
print('Today at Albaum the sun raised at {} and get down at {}. Current time is: {}'.
      format(today_sr.strftime('%H:%M'), today_ss.strftime('%H:%M %Z'), curr_time.strftime('%H:%M %Z')))

ts_today_sr = int(today_sr.timestamp())
ts_today_ss = int(today_ss.timestamp())
ts_curr_time = int(curr_time.timestamp())

if (ts_curr_time > ts_today_sr and ts_curr_time < ts_today_ss):
    print('> Current time {} is INSIDE daylight (sunrise: {} // sunset: {})!'. format(ts_curr_time, ts_today_sr, ts_today_ss))
else:
    print('> Current time {} is OUTSIDE daylight (sunrise: {} // sunset: {})!'. format(ts_curr_time, ts_today_sr, ts_today_ss))


```

Output:
```
Today at Albaum the sun raised at 08:30 and get down at 16:38 Mitteleuropäische Zeit. Current time is: 11:39 Mitteleuropäische Zeit
> Current time 1641551995 is INSIDE daylight (sunrise: 1641540600 // sunset: 1641569880)!
```


### 2. Install and test Scheduler

Installation: `pip3 install schedule`

Test Library:
```python
import schedule
import time
from datetime import datetime, timezone

def job():
    curr_time = datetime.now().astimezone()
    print("I'm working...{}".format(curr_time.strftime('%H:%M:%S %Z')))

schedule.every(1).minutes.do(job)
schedule.every().hour.do(job)
schedule.every().day.at("10:30").do(job)

while True:
    schedule.run_pending()
    time.sleep(30)

```