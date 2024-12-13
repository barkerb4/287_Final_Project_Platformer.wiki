This page is are the issues we ran into during our development of our project

1) The initial problem we ran into was that we could not figure out how to implement our own image onto the VGA driver but finally we realized that we needed to convert an jpeg image onto a mif file. Luckily Peter Jamison provide a matlab code that converted a jpeg into a mif file and we were able to implement our own image onto the screen. 

2) Next we ran into the problem of not being able to move our pixel. We began to debug our program and created our FSM and we were able to move a pixel but the problem we ran into was that the pixel moved so fast on our screen. Once we would press a button a screen that looked like snowflakes would appear. The next thing we did was that we remodeled out FSM and once we did that we were able to move a pixel on the screen but the pixel ended up being an full line of pixel across the screen. We also could not solve this problem so we completely restarted our FSM

3) We created our next FSM and we still could not complete the movement of the pixel correctly so we started to implement the next part of the code.