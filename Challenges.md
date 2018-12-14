There were a few noteworthy challenges along the way.

## VGA
Getting VGA to properly output our image took significantly longer than either of us anticipated. For a long period of time we attempted to develop our own VGA code before deciding it would be more prudent to reference other code online. Even still, properly tailoring VGA source code for our the size and resolution of our particular image proved to be a difficult task.

## Memory
Setting up the memories in such a way that we could efficiently access the information we needed to perform kernel convolution was difficult initially simply because we did not understand how on board memory worked. With some persistence and documentation referencing we came to realize we were over-complicating it and that it's fairly straightforward.

## limitations of 8-bit color
While we did not really have a choice, manipulating 8-bit color proved to be frustrating at times because of the limited range of each color value. Addressing overflow and dividing issues constituted a significant portion of the bugs we had to address while developing our kernel convolution algorithm.