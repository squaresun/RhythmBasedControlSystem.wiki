#### Judge is the system giving the result about player's input and calling the corresponding action.

#### In other words, it knows (_Is player following the beats?_) and it will gives the next action with respect to the _measurement_.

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
###### 😷If you still don't understand what does the parameter(s) means, don't worry, I will try to explain in the following sections. ######
---
In general, the measurement function would be invoked by each time at:
1. user input⌨️
2. the time when player missed the beat (__miss checker__)💔

###### ⚠︎You should define the event which is going to be invoked after the measurement. ######
###### ⚠︎The measurement should be working once the function Judge.prototype.startStopWatch() called. ######

## Measuring mechanism
Measuring points: Timing of each periodic beat. The player input timing should follow these beats (measuring points). 
 
Perfect cutoff: Time duration between the ending point of the interval of **Perfect** and measuring point.  

Miss cutoff: Time duration between the starting point of **Miss** and measuring point.

---

[[images/1.png]]

The measured result would be returned using the **Judge.prototype.measure()** function in Judge. For example, when input is **Perfect**😀, it returns 0. Similarly, when input is **Miss**😟, it returns 1. The results between the timing of **Perfect** and **Miss** will be linear interpolated.

---

[[images/2.png]]

The above diagram shows the rundown of the periodic measures if _bar divisor_ = 4. __Bar divisor__ defines the number of beats in a bar, for example, if _bar divisor_ = 2, there would be one beat located on median timing of the bar and one beat located on the end of the bar. __Offset__ means the time gap before measuring started (Silence time of the song beginning). __Beat interval__ means the duration between beats and __bar interval__ means the duration of a bar.

Beat interval is calculated by:

![f1]


🔆Notice that it should be, in general,

![f2]

## Checkout mechanism

#### The beat will be eliminated once measured. You can define the maximum beat numbers that located after the current beat.

#### The following example shows the situation after 4 input measures at current time when _checkout maximum beats count_ = 2.

[[images/3.png]]

In other words, _checkout maximum beats count_ is set to prevent player keeps input rapidly, without following the beats, and makes the game can't be continued. 

> 😷You can start the game with its value being 9999999 and inputs rapidly to see the result if you still can't imagine how important it is.

## Invoking event functions when measured

#### In order to make events acting with beats, you can define the functions that would be automatically invoked after checkout. 

Those function should be attached on the **$gamePlayer.judge** object using **Judge.prototype.attachBeatEventListener()** and it will return the object of function listener that can be used to detach the attachment. Don't forget to bind the object that calls the attached function.

[[images/4.png]]

## Miss checker

When the judging system start working, the miss checker function will be automatically bound by the setTimeout() function with fixed delay interval, which means Judge.prototype.missCheck will be called each time when the _current time = measuring point timing + miss cutoff_.
If the player hasn't input on the current beat, a measure would be taken automatically and
returns _measured result_ = 1 (i.e. **Miss**).

> The reason of using a sequence of setTimeout() instead of one setInterval() is to prevent influence from the first delay of setInterval() called. In my approach, the previous delay time would be compensated on next delay time of using setTimeout().

---

Next Page:

[Input](https://github.com/squaresun/RhythmBasedControlSystem/wiki/Input)

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=BeatInterval=\frac{60000}{BPM}\cdot\frac{4}{BarDivisor}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=MissCutoff<\frac{BeatInterval}{2}