# Adding Drawables in android

### There are two possible approaches to draw graphics in android:

1. Drawing graphics or animation on a View object in layout. By using this option, the system’s rendering pipeline handles the graphics. It’s the responsibility of developer to define the graphics inside the view.
2. Drawing graphics on a Canvas object. To use this approach, pass your Canvas to appropriate class’ onDraw(Canvas) method. Use drawing methods in Canvas. This option puts in control of any animation.

## Comparison:
1. Drawing to a View is a good choice when drawables and animations are simple and which do not need to change dynamically, and are not a part of performance intensive app such as a game. Note: you should draw your graphics into a view when you want to display a static graphic or predefined animation, within an otherwise static app.
2.  Drawing to a Canvas is better when app needs to regularly redraw itself. Apps, such as games, should draw to the canvas on their own.

### Choice:
Canvas

### Using Canvas:
There are more than one way to do this:
1. In application’s main thread, wherein you create a custom view component in layout, call invalidate() and then handle onDraw(Canvas) callback.
2. In a worker thread, that manages a SurfaceView, use drawing methods of the Canvas. You don’t need to call invalidate().

### Details:
Application’s requirements that need specialized drawing and control of the graphics animations can be achieved by drawing to a Canvas class. A canvas serves as a pretense, or interface to the actual surface upon which your graphics are drawn. Draw operations can be performed to the Canvas. Through the Canvas, application actually draws to the underlying Bitmap, which is placed into the window.

### 1. Drawing into the onDraw(Canvas):
       If you are drawing directly into the onDraw(Canvas), then Canvas is already provided to you and you just need to place your drawing calls upon it.

### 2. Drawing into SurfaceView:
       If you are drawing on Surface view, you need to acquire Canvas from lockCanvas().

**Note:** We can create a Canvas object as well by defining underlying bitmap object. However, it is not recommended. Recommendation are:
1. Using Canvas provided by onDraw(Canvas)
2. Getting Canvas from lockCanvas() 

### Approaches using Canvas:
### _**1. Drawing on a view:**_
	If application does not require a significant amount of processing or a high frame rate(for eg. chess game, a snake game or any other slowly animated application), then you should consider creating a custom view and drawing with a Canvas in the View.onDraw(Canvas) callback. The most convenient aspect of this is that the Android framework provides a predefined Canvas that can perform your drawing operations.

### **Steps:**
1. Create a subclass of View and implement the onDraw(Canvas) callback, which the Android framework calls to draw the view. 
2. Then perform the draw operations through Canvas object, which is provided by the framework.
3. Android framework only calls onDraw(Canvas) when necessary. When it is time to redraw your application, you must invalidate the view by calling invalidate()
4. Calling invalidate() indicates that you had like your view to be drawn. Android calls your view’s onDraw(Canvas) method, though the call is not guaranteed to be instantaneous.
5. Inside your view’s onDraw(Canvas) method, call drawing methods on the Canvas or on other classes’ methods that can take your Canvas as an argument. 
6. Once your onDraw() finishes, the Android framework uses your Canvas to draw a bitmap that is handled by the System.
**Note**: To invalidate a view from a thread other than application’s main thread, you must call postInvalidate() instead of invalidate()

### _**2. Drawing on a SurfaceView:**_
	SurfaceView is a special subclass of View, that offers dedicated drawing surface within the view hierarchy. The goal was to offer this drawing surface to application’s worker thread, this way application won’t have to wait until system’s view hierarchy is ready to draw. Instead a worker thread has a reference to SurfaceView object, that can draw to its own Canvas at its own pace.

### **Steps:**
1. Create a subclass of SurfaceView. This class should implement SurfaceHolder.Callback interface, which provides events that happen in underlying Surface object such as when it is created, changed or destroyed. These events let you know when you can start drawing, whether you need to make adjustments based on new Surface properties, and when to stop drawing and potentially terminate some tasks. The class that extends SurfaceView is also a good place to define the worker thread, which calls all the drawing procedures in your canvas.
2. Instead of handling the Surface object directly, handle it via SurfaceHolder. After your SurfaceView object is initialized, you can get SurfaceHolder object by calling getHolder(). You should register your SurfaceView object to receive notifications from the surface holder by calling addCallback(). Then implement each of the SurfaceHolder.Callback method in your SurfaceView class.
3. You can draw to surface canvas from a worker thread that has access to SurfaceHolder object. Perform following steps from inside the worker thread every time application needs to redraw the surface-
    1. Use lockCanvas() to retrieve the Canvas object.
    2. Perform drawing operations on the Canvas.
    3. Unlock the Canvas by calling unlockCanvasAndPost(Canvas), passing the Canvas object that was used for drawing operations.
4. The surface draws the Canvas considering all the drawing operations performed on it.

**Note:** Every time you retrieve the canvas from the SurfaceHolder, the previous state of the canvas is retained. In order to properly animate your graphics, you must repaint the entire surface; i.e. paint on the previous surface to make it disappear. For example, you can clear the previous state of the canvas by filling in a color using the drawColor() method or setting a background image using the drawBitmap() method. Otherwise, your canvas could show traces of previous drawings.

