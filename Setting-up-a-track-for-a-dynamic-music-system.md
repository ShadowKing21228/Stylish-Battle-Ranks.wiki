It is very easy to create a setting. To make it, create it in your game's directory in _config/stylishbattleranks/music_ a .json file with the same name as the track. 

For example, if the track is called _burythelight.ogg_, name the setting as _burythelight.json_.
So, let's move on to the content. To understand how to fill in the form, you first need to understand how the system works.

![DynamicMusicSystem](https://github.com/user-attachments/assets/0e85a4e0-8214-49d2-acf0-211dc0bb244b)

Imagine that the track is a line, and the blue circle represents its current time. There are two circles, representing two different time situations.
In the mod, there are also two objects on the timeline: the Style Rank, which has a total of 7 ranks, one for each. These ranks are responsible for the track's starting point at a given rank, as well as transitioning the track to this rank when the rank increases or decreases. On the image, they are marked as blue cylinders.

The transition happens at the style ranks to make it smoother in the context of the track itself, rather than happening instantly.
However, if the "transition" happens only at the rank timecodes, it would take quite a while.

That’s why there are checkpoints — they are used to quickly jump the current time to the corresponding rank's time. You can set them in an unlimited number wherever you see fit. 

If we assume that the player's current rank is C, then at both timecodes, they will immediately move to C, as the checkpoints are placed there. Naturally, this means that one has increased the rank, and the other has decreased it.

Now, here’s how it looks in JSON:
```json
{
  "controlpoints": [
    26.5,
    39.0,
    52.0
  ],
  "styleranks": {
  "D": 67.0,
  "C" : 93.0,
  "B" : 144.0,
  "A" : 170.0,
  "S" : 181.0,
  "SS" : 259.0,
  "SSS" : 285.0
  }
}
```
There can be as many checkpoints as you want, while the style ranks are always 7 — no more, no less.


I recommend placing the checkpoints in appropriate transition spots. I have placed some in the file, as an example [for this track](https://www.youtube.com/watch?v=nLnzGgMkds4&ab_channel=CaseTech279). Good luck!