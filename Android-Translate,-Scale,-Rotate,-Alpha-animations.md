[PropertyAnimationsActivity (Github)](https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/Animations/app/src/main/java/androideverywhere/example/animation/activity/PropertyAnimationsActivity.java)

Tween animation is used to translate, rotate, scale and alpha any type of the view in android. Let's start understanding different animations.

**Translate**
View can be moved from one point ( x1, y1 ) to another point ( x2, y2 ) on screen using translate tween animation. In example I used [ObjectAnimator](https://developer.android.com/reference/android/animation/ObjectAnimator.html) class for animation which is introduced in API 11

```bash
ObjectAnimator animX,animTranslationX;

private void initTranslationX(View view) {
    animTranslationX = ObjectAnimator.ofFloat(view,View.TRANSLATION_X, 0, 150);
    setAnimValues(animTranslationX,activity.getResources().getInteger(R.integer.anim_duration_medium),ValueAnimator.REVERSE);
}

private void initX(View view) {
    animX = ObjectAnimator.ofFloat(view,View.X, 0, 150);
    setAnimValues(animX,activity.getResources().getInteger(R.integer.anim_duration_medium),ValueAnimator.REVERSE);
}

public void setAnimValues(ObjectAnimator objectAnimator,int duration,int repeatMode)
{
      objectAnimator.setDuration(duration);
      objectAnimator.setRepeatCount(ValueAnimator.INFINITE);
      objectAnimator.setRepeatMode(repeatMode);
      objectAnimator.setInterpolator(new LinearInterpolator());
}
```
**Note**: View.X starts animation from absolute position whereas View.TRANSLATION_X starts animation from views x ( left ) and y ( top )

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/translate.gif" width="250" height="480" />

There are 4 parameters to be passed in ObjectAnimator.ofFloat() - 1. view to passed, 2. property, 3. x position 4. y position respectively. Always use [ViewTreeObserver](https://developer.android.com/reference/android/view/ViewTreeObserver.html) before start animation as it return true position of view once it loaded..!

So this is how translate tween animation works..you can find full source code on my Git. Download link is at the bottom of the page.

**Rotate**

There are 3 properties for rotation tween animation View.ROTATION, View.ROTATION_X and View.ROTATION_Y which rotates view clock-wise, counter clock-wise, on X axis and on Y axis.

**Rotate clockwise and anti-clockwise**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/rotate_cw_anticw.gif" width="250" height="170" />

**Rotate X axis**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/rotate_x.gif" width="250" height="120" />

**Rotate Y axis**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/rotate_y.gif" width="250" height="120" />

