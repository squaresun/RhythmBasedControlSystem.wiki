#### Since the UI of rhythm is one of the core component, I provided a simple UI in this plugin. In order to make your own UI stuff, I am going to explain my implementation.

#### The UI Manager handles the **UI notes** movement and measure area placement. 

> ⚠️UI Manager occupied the first _(1 + poolsize * 2)_ pictures in object: $gameScreen. If you want to show pictures, you should not use those id; or you can adjust the id.

[[images/img13.png]]

The notes’ x-coordinate determined by the game player’s judge stopwatch time and the measure area picture scales with the miss cutoff point of judge, which means the it wouldn’t be a **Miss** when the note lies on the measure area picture.

The scaling of measure area (picture size = 64px*64px) would be:

![f3]

You can define the UISpeed in range [1, 100], which determines the notes’ traveling speed.

> ⚠️The images should stores in _/img/pictures/_

---

Next Page:

[Stage Manager](https://github.com/squaresun/RhythmBasedControlSystem/wiki/Stage-Manager)

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=scaling=\frac{MissCutoff}{BeatInterval}\cdot\frac{408\times{UISpeed}}{64}\times100