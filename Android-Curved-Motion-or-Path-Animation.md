[CurveMotionActivity(Github)](https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/Animations/app/src/main/java/androideverywhere/example/animation/activity/CurveMotionActivity.java)

Curved motion or path animation is introduced in Android 5.0 (API level 21). The ObjectAnimator class has new constructors that enables you to animate coordinates along a path.

Suppose there is requirement to animate view on image I took 'Lightning bolt' image. Look at the following GIF..!

The view is animated on image as it requires to take care certain things while animating. First get co-ordinates ( points ) on which view is animated. How can it be taken ? Use any photo editing tool like Photoshop, GIMP ( I am using GIMP ) to get co-ordinates. In above example there are 4 points ( 44, 43 ) , ( 164, 136 ) , ( 76, 165 ), ( 196, 273 ) that I took. Now ( 44, 43 ) is our first point to which animation is started. So view needs to move on ( 44, 43 ) by path.moveTo( x, y ) method.

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/curve_motion_image.gif" width="250" height="480" />

I put image in drawable folder so co-ordinates ( points ) need to be calculated for different densities. This can be done by getting scale factor. You can find relevant code in my Github example..!

```bash
Point[] path = {
            new Point(44, 43),
            new Point(164, 136),
            new Point(76, 165),
            new Point(196, 273)
    };

private void animateCurveMotion(View view)
{
     Path path = new Path();

     path.moveTo(this.path[0].x, this.path[0].y);

     for (int i = 1; i < this.path.length; i++) {
         path.lineTo(this.path[i].x, this.path[i].y);
     }

     ObjectAnimator objectAnimator =
              ObjectAnimator.ofFloat(view, View.X, View.Y, path);
     setAnimValues(objectAnimator,1200,ValueAnimator.REVERSE);
     objectAnimator.start();
}

public void setAnimValues(ObjectAnimator objectAnimator,int duration,int repeatMode)
{
      objectAnimator.setDuration(duration);
      objectAnimator.setRepeatCount(ValueAnimator.INFINITE);
      objectAnimator.setRepeatMode(repeatMode);
      objectAnimator.setInterpolator(new AccelerateDecelerateInterpolator());
}
```

The animation repeat mode is REVERSE and duration is 1200 ( i.e 1.2 seconds ). By this many possible combinations of path animation can be created. I have created certain path animations as following:

**Rectangle**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/curve_motion_rect.gif" width="250" height="480" />

**Line**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/curve_motion_line.gif" width="250" height="480" />

**Quad**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/curve_motion_quad.gif" width="250" height="480" />

Download code @

[Curved Motion or Path Animation](https://github.com/TheFlash20/Androideverywhere-Resources)