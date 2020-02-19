## **Design Question:** How to offer the player a refreshing experience of the traditional snake game by combining multiple level designs into one?

### Questions for surveys:

* Did you find the gameplay challenging? --> It is pretty satisfying at the moment, with the potential to be a lot more challenging and engaging. The current color-based system is not very friendly for color-blinded people: mixing colors with different values can easily fix this. 

* How do you find the 3D platform? --> It feels interesting and real, although the shadows make the dodging process more tricky than it should. Re-calibrating the lighting system will make the stage's visual clearer. 

* Did you experience anything that irritated you while playing? --> The shadow was the biggest problem, but other than that it was pretty enjoyable.

* Do you have any suggestions to enhance the experience? --> Moving stages or color-changing obstacles might be a good idea. The shadow and lighting can also be tweaked to create more challenging levels (a night-time stage for example).


--------------------------------------------------------------------------------------------------------------------
### Design questions, playtesting and troubleshooting notes:

* **How to combine multiple snake stages into one single level? ** --> There are many ways to approach this central question. The obstacles can move around, scale or rotate after a certain checkpoint (every 10 points for example). The current color-based system is, however, a novel idea that is worth experimenting with, as it creates a changing dialogue between the player character (the snake) and the game environment (the obstacles). Moreover, a seemingly complicated level creates an interesting visual effect: the player might think that they are surrounded everywhere by block, but it is pretty much open space in which the only limitation is those of your own color. 

* **Was there a bug?** --> There was a problem with the movement frequency that is supposed to change the snake's speed. The variable's value always gets reset to 0.1f when it's called by the function. It hasn't been trouble-shooted, but the issue can be temporarily fixed by declaring the variable right inside the movement frequency function (which in turn makes it very difficult to gradually speed up the snake). The surface of the obstacles also led to unintended collision reaction (this can be fixed by narrowing down the detection zone).

* **What are the potential variations** 
The whole snake can change its color, and the player will lose if, for example, the snake eats a yellow “fruit” while a part of its body is still passing through the yellow obstacle.
The obstacles can start to move around, scale or rotate the longer the snake becomes (however the current location of the whole snake should be taken into account).
A multiplayer mode (or versus AI mode) can be very promising, as it creates a more competitive and challenging environment (the snake can bites each other and die even in collaborative mode). 

--------------------------------------------------------------------------------------------------------------------
### Resources and references:
* How to create a 3D snake game on Unity: https://www.youtube.com/watch?v=8ztq9fQT6Kc
