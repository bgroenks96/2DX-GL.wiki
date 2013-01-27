_The full source for this tutorial can be found in the project source repository:_ 
_demos/com/snap2d/demo/render/_

Snapdragon2D aims to facilitate game development by making dedicated rendering of graphics/sprites/etc easy and quick to implement.  Before we start writing code, let's get a brief overview of the APIs we will be using in this demo:

**com.snap2d.gl package important components**
* The Display class is our first step.  It allows us to create the window that contains everything we render.  It also gives us access to the rendering handle.
* The RenderControl class is our rendering handle.  We obtain it through Display's `getRenderControl(int)` method.  It's the largest and most important component of the Snapdragon2D graphics library.  It handles the game thread which executes the game loop (update logic and rendering).
* The Renderable interface is the model for objects that want to be rendered on screen.  Objects of type Renderable are registered with RenderControl in order to be rendered on screen and called for logic updates.  _Note: Renderable objects typically are both rendered and updated, but there is no reason why you can't ignore one or the other if the situation calls for such design._

So where do we start?  We'll make a class called DrawStuff with a main method to run the program:

    public class DrawStuff {
	
	    public static void main(String[] args) {
		    // put program stuff here
	    }
    }

Next we will create the Display object and obtain a RenderControl object from it:

		// create the Display; note that Type is an inner-type of Display
		// you will need to import com.snap2d.gl.Display.Type for this to work
		Display disp = new Display(800, 600, Type.WINDOWED);
		RenderControl rc = disp.getRenderControl(2);

For brevity, we will create our Renderable object as an anonymous inner class.  Remember, however, that Renderable is an interface and thus the same code can be written in a separate compilation file or inner class.  Also remember that this code is still in the main method:

		Renderable obj = new Renderable() {

			@Override
			public void render(Graphics2D g, float interpolation) {
				// drawing code goes here
			}

			@Override
			public void update(long nanoTimeNow, long nanosSinceLastUpdate) {
				
			}

			@Override
			public void onResize(Dimension oldSize, Dimension newSize) {
				
			}
			
		};

We won't worry about the `update` and `onResize` methods right now.  Instead let's focus on using Java's Graphics2D (in context, that's the Graphics object created by RenderControl's buffer image) to draw some simple geometry and text:

		g.setColor(Color.BLACK);
		g.drawString("Hello Snapdragon2D!", 50, 50);
		g.setColor(Color.RED);
		g.fillOval(100, 100, 100, 100);

The interpolation parameter is also supplied by the rendering engine.  This is a fraction determined by how much time has passed since the last render.  You can interpolate the new position using this fraction and help prevent skipping in an object's movement.  However, since we are only drawing static graphics right now, we can ignore this parameter.

Now let's add one of the advanced geometries from the `bg.x2d.geo` package (2DX-GL):

		Hexagon2D hex = new Hexagon2D(300, 100, 100, Color.BLUE, true);
		hex.draw(g);

And the final product should look like:
![screenshot](http://dl.dropbox.com/u/34206572/Misc/snapshot1.png)

You can use the same Graphics2D object to draw images loaded via the `ImageLoader` class (or any other method of loading Images).  Consult the JavaSE [documentation](http://docs.oracle.com/javase/6/docs/api/) for more information on using Graphics2D (java.awt package).

This concludes the basic rendering tutorial.  You should now be able set-up the core components of Snapdragon2D Graphics to render objects on screen.  We will use these same components a lot more in later tutorials.