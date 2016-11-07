Welcome to the android-openGL-canvas wiki!

### The Usage of the codes:
* OffScreenCanvas, see the OffScreenActivity for more detail.

```java
        OffScreenCanvas offScreenCanvas = new OffScreenCanvas(400, 400) {
            @Override
            protected void onGLDraw(ICanvasGL canvas) {
               //draw things
            }
        };
        offScreenCanvas.start();
        // call offScreenCanvas.getDrawingBitmap to fetch bitmap
```


