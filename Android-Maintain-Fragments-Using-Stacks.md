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

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/stacks_of_fragments.gif" alt="stacks_of_fragments_hierarchy" width="250" height="400" />

In the example there are 5 tabs as:
<strong>Tab Home | Tab Events | Tab Search | Tab Chat | Tab Profile</strong>
Tab Events further have 3 screens ( Event1, Event2 and Event3 ) and Tab chat have 2 screens ( Chat1, Chat2 )

```bash
/* A HashMap of stacks, where we use tab identifier as keys.. */
public HashMap<String, Stack> mStacks;
private void init(){
     mStacks = new HashMap<>();
     mStacks.put(Constants.TAB_HOME, new Stack<Fragment>());
     mStacks.put(Constants.TAB_EVENTS, new Stack<Fragment>());
     mStacks.put(Constants.TAB_SEARCH, new Stack<Fragment>());
     mStacks.put(Constants.TAB_CHAT, new Stack<Fragment>());
     mStacks.put(Constants.TAB_PROFILE, new Stack<Fragment>());
}
```
Take HashMap of key as String and Value as Stack of fragment. There is Constants file where all keys are defined. By keeping the separate instance of the stack we can keep the track of the fragments that we add in each of the tabs so that it is well manageable.

```bash
private void setSelectedTab(String tabId){
     llHome.setSelected(false);
     llEvents.setSelected(false);
     llSearch.setSelected(false);
     llChat.setSelected(false);
     llProfile.setSelected(false);

     if (tabId.equals(Constants.TAB_HOME)) {
         llHome.setSelected(true);
     } else if (tabId.equals(Constants.TAB_EVENTS)) {
         llEvents.setSelected(true);
     } else if (tabId.equals(Constants.TAB_SEARCH)) {
         llSearch.setSelected(true);
     } else if (tabId.equals(Constants.TAB_CHAT)) {
         llChat.setSelected(true);
     } else if (tabId.equals(Constants.TAB_PROFILE)) {
         llProfile.setSelected(true);
     }

     Constants.mCurrentTab = tabId;
     if (mStacks.get(tabId).size() == 0) {
         /*
          * First time this tab is selected. So add first fragment of that tab. Dont need animation, so that argument is false. We are adding a new fragment which is not
	  * present in stack. So add to stack is true.
	 */
         if (tabId.equals(Constants.TAB_HOME)) {
             pushFragments(tabId, new HomeFragment(), false, true);
         } else if (tabId.equals(Constants.TAB_EVENTS)) {
             pushFragments(tabId, new EventsFragment(), false, true);
         } else if (tabId.equals(Constants.TAB_SEARCH)) {
             pushFragments(tabId, new SearchFragment(), false, true);
         } else if (tabId.equals(Constants.TAB_CHAT)) {
             pushFragments(tabId, new ChatFragment(), false, true);
         } else if (tabId.equals(Constants.TAB_PROFILE)) {
             pushFragments(tabId, new ProfileFragment(), false, true);
         }

     } else {
         pushFragments(tabId, mStacks.get(tabId).lastElement(), false, false);
     }
}
```
This method is used to switch between tabs. it also changes the selected state of the tabs and sets the current tab id in Constants.mCurrentTab

**How to push fragment to the stack?**
```bash
public void pushFragments(String tag, Fragment fragment, boolean shouldAnimate, boolean shouldAdd) {
     if (shouldAdd)
     mStacks.get(tag).push(fragment);

     FragmentManager manager = getSupportFragmentManager();
     FragmentTransaction ft = manager.beginTransaction();

     if (shouldAnimate)
     ft.setCustomAnimations(R.anim.slide_in_right, R.anim.slide_out_left);

     ft.replace(R.id.fragmentContainer, fragment,fragment.getClass().getSimpleName());
     ft.commitAllowingStateLoss();
}
```
When new fragment is replaced, it is being added in stack of the selected tab. There are other method params for animation and whether fragment should be added in stack or not.

**How to pop fragment from the stack?**

```bash
public void popFragments(boolean shouldAnimate) {
    /*
     * Select the second last fragment in current tab's stack.. which will be shown after the fragment transaction given below
     */
    Fragment fragment = mStacks.get(Constants.mCurrentTab).elementAt(mStacks.get(Constants.mCurrentTab).size() - 2);

     /* pop current fragment from stack.. */
     mStacks.get(Constants.mCurrentTab).pop();

     /* We have the target fragment in hand.. Just show it.. Show a standard navigation animation */
     FragmentManager manager = getSupportFragmentManager();
     FragmentTransaction ft = manager.beginTransaction();

     if (shouldAnimate)
     ft.setCustomAnimations(R.anim.slide_in_left, R.anim.slide_out_right);

     ft.replace(R.id.fragmentContainer, fragment);
     ft.commitAllowingStateLoss();
}
```
On press of back button the current fragment is pop from selected tab's stack and its replaced.

**Other useful methods**

```bash
public void clearStack() {
       mStacks.get(Constants.mCurrentTab).clear();
       setSelectedTab(Constants.mCurrentTab);
}

public void goToFragment(String fragmentName){
    for (int i = 0; i < mStacks.get(Constants.mCurrentTab).size() ; i++) {
        if(mStacks.get(Constants.mCurrentTab).get(i).getClass().getSimpleName().equalsIgnoreCase(fragmentName)){
            Fragment fragment = mStacks.get(Constants.mCurrentTab).get(i);
            clearStack();
            pushFragments(Constants.mCurrentTab,fragment,false,true);
        }
}
    }
```

clearStack() method will clear stack in selected tab and replace the main tab fragment
goToFragment() method will clear stack in selected tab and replace the fragment

Voila...! Let me know if you find any typo or improvement. Leave your comment if you have any query. I am happy to help you

**Download code @**
[StacksOfFragments](https://github.com/TheFlash20/Androideverywhere-Resources)

