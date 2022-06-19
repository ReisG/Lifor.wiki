# Welcome to Lifor!

## What is Lifor?
Lifor is an application that would help you to organize your time.\
Basically, that is your daily schedule that would inform you:
- how many time is there for an activity to begin
- and how many time is there until an activity ends

You don't have to count time by yourself anymore. Lifor will count time for you.

## Target auditory
Our base auditory we see as **students** and **teachers** who must remember several things and activities they must accomplish.
For example, teacher must remember classroom where he (or she) must give a lecture in.
Students need to remember what subjects they have at certain day, when each of them starts and ends. That might be helpful for them if someone helped them.

They both can have this app to have their activities sheduled all in one place. We expect that this audience expect very simple interface that they can learn very fast. It might be helpful for them to introduce app features when they start it at first time. Otherwise they won't use it.

In future (when we add activity recommendations and together activity) our audience will grow and will not be limited on only students and teachers.

## What devises would it work on?
We plan to make Lifor as an Android application powered with Python (Kivy framework). We plan to give it a beautiful graphical interface.\
Now, to make main mechanism work properly, we are making a console version for Windows, Linux and MacOs with Python installed.


## How can I use Lifor?
### On current moment
1. You need to clone a repository to your devise.
2. Go to ```Lifor/.data``` and fill database for each day in conformity with format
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
3. Just run ```Lifor/main.py``` on your computer
You'll see timetable of your activities. There will be activities you you're doing, and activities you need to do today.\
You will see how many time will your activity continue, how many time is there for activity to end.

### In future
In near future, we hope, you'll download this application from Google Play Market.

## Our team
1. [ReisG](https://github.com/ReisG)
2. [fresh-ops](https://github.com/fresh-ops)
3. [RestScr](https://github.com/RestScr)
