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
currTimeStamp = datetime.now().astimezone()
print('Today at Albaum the sun raised at {} and get down at {}. Current time is: {}'.
      format(today_sr.strftime('%H:%M'), today_ss.strftime('%H:%M %Z'), currTimeStamp.strftime('%H:%M %Z')))


```


### 2. 