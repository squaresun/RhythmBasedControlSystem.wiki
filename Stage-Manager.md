#### The class manages the count down time before the game starts and the song name of the background music.

> ⚠️Notice that you should not bind the background music via the RPG Maker system since I observed some delay problems when using that.

I tried to deal with the delay problems but different devices seems would have different delay time on playing the BGM. You can set the global offset in Stage Manager to cope with this problem.

You would need to call **$stage.startCountDown()** when player loaded into the map and don’t forget to call **$stage.finalize()** before changing map.