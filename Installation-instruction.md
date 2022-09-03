# Console Versions


## Setting up app on Windows, MacOs, Linux
1. First, you need to download the latest version of our application. You can find it in Releases section on this repository.
2. Extract archive in any trace you want.
3. [Set your daily schedule](https://github.com/ReisG/Lifor/wiki/Installation-instruction#adding-schedule-database)
4. Now you can use app by running `main.py` file.

## Setting up app on Android (QPython)
1. To use this app on Android you need to download [QPython](https://github.com/qpython-android/qpython/releases/tag/3.0.1) on your devise. <!-- There must be a link to Google Play Store but I couldn't reach it -->
2. Download our app archive from GitHub repository
3. Extract archive on `Phone Storage/qpython/projects3/` folder.
4. Go to `shedlib/Parsering/parsing.py` and change `Parser.__datadir` value to `"projects3/Lifor-<YOUR-LIFOR-VERSION>/.data"`
5. Change `datadir` value to `"projects3/Lifor-<YOUR-LIFOR-VERSION>/.data"`
6. [Set your daily schedule](https://github.com/ReisG/Lifor/wiki/Installation-instruction#adding-schedule-database).

To use app you need to:
1. Open QPython application on your devise.
2. Go to `Programs/Projects`
3. Find Lifor application press on it and click run

## Adding schedule database

There is few simple steps to set you daily schedule in application database:
1. Create a file named `make_schedule.py` with code represented down here

```Python
from shedlib.Time.Time import Time
from os import system

WEEK_DAYS = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]

datadir = '.data'

for i in range(7):
   system("cls||clear")
   print(f"{WEEK_DAYS[i]}")
   inp = input("Enter \"/make\" to create schedule of this day or \"/next\" to go to following day >>> ")

   if inp == "/make":
      with open(f"{datadir}/{WEEK_DAYS[i][0:3]}.shdl", "w") as day:
         print("To finish schedule enter \"/next\"")

         inp = input("Enter name of event or command >>> ")
         event = ""    
         while inp != "/next":
            event = inp + "$#$"

            inp = input("Enter start time in format hh:mm:ss >>> ")
            start = Time()
            start.set_in_hms_format(*list(map(int, inp.replace(" ", "").split(":"))))
            event += str(start.get_seconds()) + "$#$"

            inp = input("Enter end time in format hh:mm:ss >>> ")
            end = Time()
            end.set_in_hms_format(*list(map(int, inp.replace(" ", "").split(":"))))
            event += str(end.get_seconds())

            print(event, file=day)

            inp = input("Enter name of event or command >>> ")
```

2. Run this file.
3. Follow instructions.

Now you can run app with `main.py` file.


## Developer notes
### Data format (.shdl data format)
Data is stored in `Lifor/.data` folder in files with `.shdl` extension.

Data stores according to format:
```
EventName1$#$StartTime$#$EndTime
```

You have to enter time in seconds (from begining of day)\
Example:
```
Math classes$#$28800$#$30600       // 8:00 - 8:30
English classes$#$30600$#$32400    // 8:30 - 9:00
...
```

