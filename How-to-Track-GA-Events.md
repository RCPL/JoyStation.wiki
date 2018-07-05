[[/images/analytics-key.jpg|Google Analytics Key]]
To use Joystation, you must connect it to Google Analytics. We recommend using a new key.

While you might be familiar with using Google Analytics to track page hits and clicks to linked pages. Since JoyStation is designed to never leave a single page, those sorts of datums will be few and far between; really just when you turn the kiosk on or change the question.

Instead, JoyStation makes use of Google Analytics Events. An event has three text-entry parameters and a single numerical value. For example:
category: ""
label: "The selection on this shelf is"
action: "joy"
value: 100

[[/images/positive-negative.jpg|The three sections of joy stats: angry from -200 to -100, unhappy to happy from -100 to 100, and blissfull from 100 to 200]]
The value of each joy entry is averaged over the course of each hour, day, week, and month. When viewed linearly, you can track a general mood over time. The full scale ranges from -200 to +200.
- -200 angry
- -100 unhappy
- 0 neutral
- 100 happy
- 200 blissfull

[[/images/analytics-avg-value.jpg|Events > Avg. Value]]
To view those stats, navigate to **Behavior > Events > Top Events** and access the **Event's average value**


[![How to set up event tracking (video)](http://img.youtube.com/vi/IqDEuTLVraA/0.jpg)](http://www.youtube.com/watch?v=IqDEuTLVraA "How to set up event tracking (5:00)")
<!-- 


Getting up and running


Looking at today's events

Daily reports

Filtering

**Behavior > Events> Top Events**


Exporting data to csv

connecting to data    -->