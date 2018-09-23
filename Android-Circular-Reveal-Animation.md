[CircularRevealAnimationsActivity (Github)](https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/Animations/app/src/main/java/androideverywhere/example/animation/activity/CircularRevealAnimationsActivity.java)

Circular reveal animation is introduced in **Android 5.0 (API level 21)**. It is very useful for single view to animate or when group of UI elements need to show or hide. Let me show you one of the best applications in the world is using this nice animation.

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/whatsapp_circular_reveal_animation.gif" width="250" height="480" />

**How does it work?**

[ViewAnimationUtils](https://developer.android.com/reference/android/view/ViewAnimationUtils.html) is utility class to call this animation. I am going to demonstrate view's reveal animation which starts from center, top-left, top-right, bottom-left and bottom-right.

**Show view with Circular Reveal Animation**
```
private void showWithRevealEffect(View view)
{
        int cx = view.getWidth() / 2;
        int cy = view.getHeight() / 2;

        // get the final radius for the clipping circle
        float finalRadius = (float) Math.hypot( view.getWidth(),view.getHeight());

        // create the animator for this view (the start radius is zero)
        Animator anim =
                ViewAnimationUtils.createCircularReveal(view, cx, cy, 0, finalRadius);
        anim.setDuration(1200);

        // make the view visible and start the animation
        view.setVisibility(View.VISIBLE);
        anim.start();
}
```

**Hide view with Circular Reveal Animation**

```bash
private void hideWithRevealEffect(final View view)
{
        int cx = view.getWidth() / 2;
        int cy = view.getHeight() / 2;

        // get the initial radius for the clipping circle
        float initialRadius = (float) Math.hypot( view.getWidth(),view.getHeight());

        // create the animation (the final radius is zero)
        Animator anim =
                ViewAnimationUtils.createCircularReveal(view, cx, cy, initialRadius, 0);

        // make the view invisible when the animation is done
        anim.addListener(new AnimatorListenerAdapter() {
            @Override
            public void onAnimationEnd(Animator animation) {
                super.onAnimationEnd(animation);
                view.setVisibility(View.INVISIBLE);
            }
        });

        // start the animation
        anim.start();
}
```
In above methods cx and cy are points to start animation from. For reverse animation change final radius to 0. It starts from the center of the view. The Hypothetical function Math.hypot (double x, double y) will return radius.

**Note**: finalRadius >= view's area always. Try to pass radius less than view's area, you can see sluggish animation..!

**Center**

```bash
int cx = view.getWidth() / 2;
int cy = view.getHeight() / 2;
```
<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/circular_reveal_center.gif" width="250" height="400" />

**Top-Left**
```bash
int cx = 0;
int cy = 0;

```
**Top-Right**
```bash
int cx = view.getWidth();
int cy = 0;
```
<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/circular_reveal_top_leftright.gif" width="250" height="480" />

**Bottom-Left**
```bash
int cx = 0;
int cy = view.getHeight();
```
**Bottom-Right**
```bash
int cx = view.getWidth();
int cy = view.getHeight();
```
<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/circular_reveal_bottom_leftright.gif" width="250" height="480" />

Animation can be started from any cx and cy. So this is it..!

Download code @

[Circular Reveal Animation](https://developer.android.com/reference/android/view/ViewAnimationUtils.html)