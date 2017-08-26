#### When you need the events act with the rhythm of the song, and you want to define a sequence of beats they act, event action invoker can do you a favour.

[[images/img6.png]]

#### You can attach the functions of events to the event action invoker, similar to the **Judge.prototype.attachBeatEventListener**, and they will act as the sequence of timing you defined.

## Multiple Event Action Invoker

#### The array of Event Action Invoker object is the member of class **Judge**. As default, at least one event action invoker object would be initialised when object Judge init. The length of Event Action Invoker array can be defined by parameter: Event Action Invoker number in Judge.

The first Event Action Invoker object is a global timer, which means its timer will be started once the judge starts. And the following objects' timer in event action invoker array are started only when **EventActionInvoker.prototype.startTimer()** is called. So, for example, you can define the events start to act only when specified switches triggered.

## Event Action Invoker structure

Each of Event Action Invoker object has an array of Event Action Slot, and the actions with the same time position would be located in the same slot. When processing a slot, that slot would call all the actions belongs to it. The following picture is an example of the flow when an Event Action Invoker object is running.

[[images/img7.png]]

## Time position

As you can see on the last graph, every **EventActionSlot** has a **Time position** which states the timing of event action to be invoked. The time positions of Event Actions defined as proportional to a bar’s duration. For instance, time position = 0.5 means the action located at the median of bar number 0.

[[images/img8.png]]

The number in front of the decimal point defines the bar that action located, starting from 0.

[[images/img9.png]]

The member of array of bars will be running one by one. It will be back to the initial bar after running the last bar you defined. Of course, there can be only one bar, bar number 0, in the Event Action Invoker.

> ⚠️ Notice that the maximum bar number only valid in the same **EventActionInvoker.prototype.addActions()**

## Activate or deactivate Event Action Invoker object

[[images/img10.png]]

Since the activating time may not exactly follow the player’s beats, the deviated time between beats and activating time will be compensated when the first setTimeout() called.

## Adding actions in Event Action Invoker

The first argument is a time position array and the second argument is the functions corresponding to time positions. The following example shows how to add actions to Event Action Invoker object.

[[images/img11.png]]

And the above rundown would be:

[[images/img12.png]]

---

Next Page:

[UI Manager](https://github.com/squaresun/RhythmBasedControlSystem/wiki/UI-Manager)