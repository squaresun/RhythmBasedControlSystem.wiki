# Judge

** Judge is the system giving the result about player's input and calling the corresponding action.**
** In other words, it knows _Is player following the beats?_. And it will gives the next action with respect to the _measurement_ **

## Parameters
Name|Unit|Description
:---|:---|:---
Song offset|Milliseconds|The blank time before the song starts
Song BPM|Beats per minute|[Tempo of the song](https://en.wikipedia.org/wiki/Tempo)
Bar divisor|N/A|[The time signature](https://en.wikipedia.org/wiki/Time_signature) (e.g. You should input _4_ if there are four quarter-note beats per bar)
Perfect cutoff|Milliseconds|Maximum time deviation which would be judged as **Perfect**
Miss cutoff|Milliseconds|Minimum time deviation which would be judged as **Missed**
Checkout maximum bars count|N/A|The maximum number of beats would checkout after current time stamp
Event Action Invoker number|N/A|How many event action invoker object are needed
###### If you still don't understand what does the parameter(s) means, don't worry, I will try to explain in the following sections. ######
---
In general, the measurement function would be invoked by each time at:
1. user input
2. the time when user missed the beat (__miss checker__)

###### You should define the event which is going to be invoked after the measurement. ######
###### The measurement should be working once the function Judge.prototype.startStopWatch() called. ######

## Measuring mechanism
Measuring points: Timing of each periodic beat. The player input timing should follow these beats (measuring points).

Perfect cutoff: Time duration between the ending point of the interval of **Perfect** and measuring point.

