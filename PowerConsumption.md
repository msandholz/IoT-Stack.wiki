# PowerConsumption
## Pre-Requisites
### 1. Install python Suntime library
Simple sunset and sunrise time calculation python library.

Installation: `pip3 install suntime`

Test Library:
```
import datetime
from suntime import Sun, SunTimeException

latitude = 51.058132448003946
longitude = 8.11301916334668

sun = Sun(latitude, longitude)

# Get today's sunrise and sunset in UTC
today_sr = sun.get_sunrise_time()
today_ss = sun.get_sunset_time()
print('Today at Warsaw the sun raised at {} and get down at {} UTC'.
      format(today_sr.strftime('%H:%M'), today_ss.strftime('%H:%M')))
```


### 2. 