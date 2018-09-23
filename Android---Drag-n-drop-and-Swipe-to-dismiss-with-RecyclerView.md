Many times when there is functionality to implement **drag n drop + swipe to dismiss** using RecyclerView we often looking for a library or some code for obvious reasons as it eats good amount of time to implement, but there is default support in support library to achieve drag and drop + swipe to dismiss. It will be easier to integrate seamlessly in your code..! I have merged the logic of these 2 great repos:

1) [Swipe To Delete](https://github.com/nemanja-kovacevic/recycler-view-swipe-to-delete)
2) [Drag N Drop](https://github.com/iPaulPro/Android-ItemTouchHelper-Demo)

I am going to explain the code part only for detail understanding please refer respected repos :)
Let's get started

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/drag_n_drop.gif" width="250" height="480" />

[MainActivity (Github)](https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/DragSwipeWithRecyclerview/app/src/main/java/com/dragswipewithrecyclerview/activity/MainActivity.java)

2 interfaces have to be implemented OnStartDragListener and RecyclerViewAdapter.IDestination in activity or fragment. There are callback methods for item is being **Undo || Deleted || Dropped** ( You know what pipe operator means ;)

```bash
@Override
public void onStartDrag(RecyclerView.ViewHolder viewHolder) {
     mItemTouchHelper.startDrag(viewHolder);
     mItemTouchHelper.startSwipe(viewHolder);
}

@Override
public void onItemRemove(int position) {
     Toast.makeText(this,"Item "+position+" is removed",Toast.LENGTH_SHORT).show();
}

@Override
public void onItemUndo(int position) {
     Toast.makeText(this,"Item "+position+" is undo",Toast.LENGTH_SHORT).show();
}

@Override
public void onItemPositionChange(int fromPosition, int toPosition) {
     Toast.makeText(this,"Item is moved from "+fromPosition+" to "+toPosition,Toast.LENGTH_LONG).show();
}
```

This is how hierarchy looks like:

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/drag_n_drop_hierarchy.png" alt="stacks_of_fragments_hierarchy" width="420" height="700" />

There are 3 interfaces used:

```bash
public interface ItemTouchHelperAdapter {

    boolean onItemMove(int fromPosition, int toPosition);

    void onDrop(int fromPosition, int toPosition);
}
```
**onItemMove** will notify the adapter class from which position drag is started and to which position item is dropped.
**onDrop** will be called only when item is dropped.

```bash
public interface ItemTouchHelperViewHolder {
  
    void onItemSelected();

    void onItemClear();
}
```
These 2 helper will be called in adapter when item is dragged and dropped
**onItemSelected** is called once drag is started.
**onItemClear** is called after item is dropped.

```bash
public interface OnStartDragListener {
   
    void onStartDrag(RecyclerView.ViewHolder viewHolder);
}
```
**onStartDrag** is called when a view is requesting a start of a drag.

**ItemTouchHelper.SimpleCallback** enables basic Drag n drop + Swipe to dismiss in RecyclerView. In code SimpleItemTouchHelperCallback class extends above call back

**Swipe to undo**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/swipe_to_undo.gif" width="250" height="480" />

**Swipe to delete**

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/swipe_to_delete.gif" width="250" height="480" />

[SimpleItemTouchHelperCallback (Github)](https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/DragSwipeWithRecyclerview/app/src/main/java/com/dragswipewithrecyclerview/dragndrop/SimpleItemTouchHelperCallback.java)

```bash
@Override
public int getMovementFlags(RecyclerView recyclerView, RecyclerView.ViewHolder viewHolder) {

    final int dragFlags = ItemTouchHelper.UP | ItemTouchHelper.DOWN;
    final int swipeFlags = ItemTouchHelper.START | ItemTouchHelper.END;

    return makeMovementFlags(dragFlags, swipeFlags);
}
```
These are the movement flags based on that:
1) ItemTouchHelper.START swipe from right and ItemTouchHelper.END means swipe from left, if swipe from right is needed then pass ItemTouchHelper.START only
2) Drag and dropd direction can be restricted to up or down

```
@Override
public boolean onMove(RecyclerView recyclerView, RecyclerView.ViewHolder source, RecyclerView.ViewHolder target) {
     if (source.getItemViewType() != target.getItemViewType()) {
         return false;
     }

     // remember FIRST from position
     if (mFrom == null)
         mFrom = source.getAdapterPosition();
     mTo = target.getAdapterPosition();

     // Notify the adapter of the move
     mAdapter.onItemMove(source.getAdapterPosition(), target.getAdapterPosition());
     return true;
}
```
This method will be called once drag and drop is initiated.

```bash
@Override
public void onChildDraw(Canvas c, RecyclerView recyclerView, RecyclerView.ViewHolder viewHolder, float dX, float dY, int actionState, boolean isCurrentlyActive) {
    View itemView = viewHolder.itemView;

    // not sure why, but this method get's called for viewholder that are already swiped away
    if (viewHolder.getAdapterPosition() == -1) {
        // not interested in those
         return;
    }

    if (!initiated) {
        init();
    }

    background.setBounds(itemView.getRight() + (int) dX, itemView.getTop(), itemView.getRight(), itemView.getBottom());
    background.draw(c);

    super.onChildDraw(c, recyclerView, viewHolder, dX, dY, actionState, isCurrentlyActive);
}
```
When swipe to dismiss is done, blank space visible if adapter is not get refreshed. The reason is the view is being removed from list but data changes have not been notified. So view needs to be drawn. check same functionality in Gmail app.

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/gmail_swipe_to_delete.png" width="250" height="480" />

```bash
@Override
public void onSelectedChanged(RecyclerView.ViewHolder viewHolder, int actionState) {
    // We only want the active item to change
    if (actionState != ItemTouchHelper.ACTION_STATE_IDLE) {
        if (viewHolder instanceof ItemTouchHelperViewHolder) {
            // Let the view holder know that this item is being moved or dragged
            ItemTouchHelperViewHolder itemViewHolder = (ItemTouchHelperViewHolder) viewHolder;
            itemViewHolder.onItemSelected();
        }
    }
 

@Override
public void clearView(RecyclerView recyclerView, RecyclerView.ViewHolder viewHolder) {
    super.clearView(recyclerView, viewHolder);

    viewHolder.itemView.setAlpha(ALPHA_FULL);

    if (viewHolder instanceof ItemTouchHelperViewHolder) {
    // Tell the view holder it's time to restore the idle state
    ItemTouchHelperViewHolder itemViewHolder = (ItemTouchHelperViewHolder) viewHolder;
    itemViewHolder.onItemClear();
    }

    if (mFrom != null && mTo != null)
    mAdapter.onDrop(mFrom, mTo);

    // clear saved positions
    mFrom = mTo = null;
}
```
These 2 methods will be called when item is being dragged and dropped.

[RecyclerViewAdapter (Github)](https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/DragSwipeWithRecyclerview/app/src/main/java/com/dragswipewithrecyclerview/adapter/RecyclerViewAdapter.java)

```bash
@Override
public boolean onItemMove(int fromPosition, int toPosition) {
    Collections.swap(itemDatas, fromPosition, toPosition);
    notifyItemMoved(fromPosition, toPosition);

    return true;
}
```
This method is called when item is being dragged and dropped so collection is changed and items will be swapped from one position to another..!

```bash
public void pendingRemoval(final int position,int swipeDir) {
     final ItemData destination = itemDatas.get(position);

     if (!itemDatasPendingRemoval.contains(destination)) {
         undoPreviousPositionsIfAny(position);
         itemDatasPendingRemoval.add(destination);
         notifyItemChanged(position);
     }else{
         if(swipeDir == ItemTouchHelper.START) {
             itemDatasPendingRemoval.remove(destination);
             notifyItemChanged(position);
             listener.onItemUndo(position);
         }else{
             itemDatas.remove(destination);
             notifyDataSetChanged();
             listener.onItemRemove(position);
         }
     }
}

private void undoPreviousPositionsIfAny(int position){
    for (int i = 0; i < itemDatas.size() ; i++) {

        if(i != position){
            if(itemDatasPendingRemoval.contains(itemDatas.get(i))){
                itemDatasPendingRemoval.remove(itemDatas.get(i));
                notifyItemChanged(i);
            }
        }
    }
}
```
This method is used to undo item or revert previously swiped item ( i.e Delete 1 item at a time )

Voila..! Let me know if you find any typo or improvement, suggestions.

**Download code @**
[Drag n drop and Swipe to dismiss with RecyclerView](https://github.com/TheFlash20/Androideverywhere-Resources)