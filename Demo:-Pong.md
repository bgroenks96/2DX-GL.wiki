_The source for this demo can be found in the snapdragon respository: com/snap2d/demo/pong/_

This demo shows a working, simple implementation of Pong built on Snapdragon2D.  It uses a lot of the various aspects of the APIs, so it should make a great reference for learning how to work with the engine.

Note that many aspects of this demo are simplistic and fast-written for the purposes of just demonstrating how to build a simple game.  For instance, the physics implementation uses real physics collisions rather than the way Pong actually behaves, so as a game it's actually quite boring.  However, it does a good job of showing how to use the 2DX-GL Physics API and how it works.

The application itself consists of only three classes: PongGame, Ball, and Paddle.  PongGame initializes and maanages the game components, and Ball/Paddle represent the ball and two pong paddles in the game (both subclass Entity).

Hopefully you will find the source for this demo helpful.  It is fully compilable with the 2DX/Snapdragon2D libraries.  You can click on the Java Web Start deployment link below to try the demo.  Enjoy.

[Play the Demo (JWS)](http://dl.dropbox.com/u/34206572/2DX-GL%201st%20Edition/demos/pong_demo.jnlp)