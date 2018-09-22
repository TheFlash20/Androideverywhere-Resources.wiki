Fragments have been making things easier in android applications since the day of release, but to maintain the backstack of fragments is pain in the head as its sometimes difficult to understand where to use [addToBackStack()](https://developer.android.com/reference/android/app/FragmentTransaction.html#addToBackStack(java.lang.String)), how to switch between the fragments, when to add or replace the fragments etc.
So Let's see how can we manage fragments using stacks.!

Before I start just check the Awesome <a href="https://play.google.com/store/apps/details?id=com.instagram.android&amp;hl=en" target="_blank">Instagram</a>:

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/instagram_fragments.gif" width="250" height="400" />

Before we start, check the flow:>
TAB HOME --&gt; Clicked on natgeo --&gt; Clicked on shark image --&gt; Shark image details screen
2) TAB PROFILE ( yeah its me ) --&gt; Options Screen
3) Back to TAB HOME ( Shark image details screen still there ) --&gt; Back --&gt; Back ( At root tab screen )
4) TAB PROFILE ( Options screen still there ) --&gt; Back ( At root profile screen )
Isn't it cool? How seamless performance it is with ease. Let's try to implement stacks of fragments.

This is how hierarchy looks like:

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/stacks_of_fragments_hierarchy.PNG" alt="stacks_of_fragments_hierarchy" width="420" height="700" />

This is what we are going to develop

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/instagram_fragments.gif" width="250" height="400" />