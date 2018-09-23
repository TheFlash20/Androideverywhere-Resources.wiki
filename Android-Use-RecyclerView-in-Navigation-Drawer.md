DrawerLayout has 2 parts:
1) Main content
2) Navigation Drawer

The best way to manage code is to make 2 fragments - one for main content and other for navigation drawer. The code will be separated and we can make customized layout for drawer.

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/navigation_drawer_recyclerview-1.gif" width="250" height="480" />

This is how hierarchy looks like:

<img src="https://github.com/TheFlash20/Androideverywhere-Resources/blob/master/AllMedia/navigation_drawer_recyclerview.png" width="420" height="700" />

Let's start with the layout

**activity_navigation.xml**

```bash
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <include layout="@layout/toolbar" />

    <android.support.v4.widget.DrawerLayout
        android:id="@+id/drawerLayout"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:openDrawer="start">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent">

            <FrameLayout
                android:id="@+id/flContainerFragment"
                android:layout_width="match_parent"
                android:layout_height="match_parent">

            </FrameLayout>

        </LinearLayout>

        <FrameLayout
            android:id="@+id/flContainerNavigationMenu"
            android:layout_width="260dp"
            android:layout_height="match_parent"
            android:layout_gravity="right"
            android:background="@android:color/white">

        </FrameLayout>

    </android.support.v4.widget.DrawerLayout>
</LinearLayout>
```
As you can see there are 2 Frame layouts 1 for Navigation drawer fragment and other for different fragments to be replaced.

**NavigationActivity.java**

```bash
package com.example.navigationdrawerwithrecyclerview;

import android.annotation.SuppressLint;
import android.os.Build;
import android.os.Bundle;
import android.support.annotation.RequiresApi;
import android.support.v4.app.Fragment;
import android.support.v4.widget.DrawerLayout;
import android.support.v7.app.ActionBarDrawerToggle;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.Toolbar;
import android.widget.ImageView;
import android.widget.TextView;

import com.example.navigationdrawerwithrecyclerview.constants.Constants;
import com.example.navigationdrawerwithrecyclerview.fragment.AboutFragment;
import com.example.navigationdrawerwithrecyclerview.fragment.FeedsFragment;
import com.example.navigationdrawerwithrecyclerview.fragment.NavigationFragment;
import com.example.navigationdrawerwithrecyclerview.fragment.NewsFragment;
import com.example.navigationdrawerwithrecyclerview.fragment.PopularTagsFragment;
import com.example.navigationdrawerwithrecyclerview.fragment.SettingsFragment;
import com.example.navigationdrawerwithrecyclerview.fragment.WatchLiveFragment;

import butterknife.BindView;
import butterknife.ButterKnife;
import butterknife.OnClick;
import butterknife.Unbinder;

import static android.view.Gravity.RIGHT;

public class NavigationActivity extends AppCompatActivity {

    DrawerLayout drawer;

    @BindView(R.id.toolbar) Toolbar toolbar;
    @BindView(R.id.toolbar_ivNavigation) ImageView toolbar_ivNavigation;
    @BindView(R.id.toolbar_tvTitle) TextView tvTitle;

    @OnClick(R.id.toolbar_ivNavigation) void onClickNavigation() {
        openCloseDrawer();
    }

    Unbinder unbinder;

    @SuppressWarnings("deprecation")
    @RequiresApi(api = Build.VERSION_CODES.LOLLIPOP)
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_navigation);
        unbinder = ButterKnife.bind(this);
        toolbar = (Toolbar) findViewById(R.id.toolbar);
        setToolbarTitle(getString(R.string.title_navigation_activity));
        toolbar.setNavigationIcon(null);
        setSupportActionBar(toolbar);

        drawer = (DrawerLayout) findViewById(R.id.drawerLayout);
        ActionBarDrawerToggle toggle = new ActionBarDrawerToggle(
                this, drawer, null, R.string.navigation_drawer_open, R.string.navigation_drawer_close);
        drawer.setDrawerListener(toggle);
        toggle.syncState();

        replaceFragment(0);
        replaceNavigationFragment();
    }

    @SuppressLint("RtlHardcoded")
    @Override
    public void onBackPressed() {
        if (drawer.isDrawerOpen(RIGHT)) {
            drawer.closeDrawer(RIGHT);
        }
        else {
            super.onBackPressed();
        }
    }

    private void openCloseDrawer() {
        if (drawer.isDrawerOpen(RIGHT)) drawer.closeDrawer(RIGHT);
        else drawer.openDrawer(RIGHT);
    }

    public void replaceNavigationFragment() {
        getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.flContainerNavigationMenu, NavigationFragment.newInstance(), "Navigation").commit();
    }

    public void replaceFragment(int position) {
        Fragment fragment = null;
        String tag = null;

        switch (position) {
            case 0:
                fragment = NewsFragment.newInstance();
                tag = Constants.TAG_FRG_NEWS;
                break;
            case 1:
                fragment = FeedsFragment.newInstance();
                tag = Constants.TAG_FRG_FEEDS;
                break;
            case 2:
                fragment = WatchLiveFragment.newInstance();
                tag = Constants.TAG_FRG_WATCH_LIVE;
                break;
            case 3:
                fragment = PopularTagsFragment.newInstance();
                tag = Constants.TAG_FRG_POPULAR_TAGS;
                break;
            case 4:
                fragment = SettingsFragment.newInstance();
                tag = Constants.TAG_FRG_SETTINGS;
                break;
            case 5:
                fragment = AboutFragment.newInstance();
                tag = Constants.TAG_FRG_ABOUT;
                break;
        }

        replaceFragment(fragment,tag);

    }

    public void replaceFragment(Fragment fragment, String tag) {
        getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.flContainerFragment, fragment,tag)
                .commit();

        setToolbarTitle(tag);
        closeNavigationDrawer();
    }

    public void setToolbarTitle(String title) {
        tvTitle.setText(title);
    }

    public void closeNavigationDrawer() {
        if (drawer.isDrawerOpen(RIGHT)) drawer.closeDrawer(RIGHT);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        unbinder.unbind();
    }
}
```

I used Butterknife for view injection. The method replaceFragment(int position) which replaces fragment based on position and replaceNavigationFragment() which replaces navigation fragment. isn't it simple ? By this way we can split code easily and makes it more readable. It will be useful if values, views to be updated.

I am going to post here only NavigationFragment code and layout file.

**NavigationFragment.java**

```bash
package com.example.navigationdrawerwithrecyclerview.fragment;

import android.os.Bundle;
import android.support.annotation.Nullable;
import android.support.v4.app.Fragment;
import android.support.v7.widget.LinearLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.util.Log;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;

import com.example.navigationdrawerwithrecyclerview.NavigationActivity;
import com.example.navigationdrawerwithrecyclerview.R;
import com.example.navigationdrawerwithrecyclerview.adapter.INavigation;
import com.example.navigationdrawerwithrecyclerview.adapter.NavigationAdapter;
import com.example.navigationdrawerwithrecyclerview.model.NavigationData;

import java.util.ArrayList;

import butterknife.BindView;
import butterknife.ButterKnife;

public class NavigationFragment extends Fragment implements INavigation {

    public static final String TAG = NavigationFragment.class.getSimpleName();

    @BindView(R.id.rvNavigation)
    RecyclerView rvNavigation;

    private NavigationAdapter adapter;

    private int array_icons [] = {R.drawable.icon_menu_news,R.drawable.icon_menu_feeds,R.drawable.icon_menu_watchlive,R.drawable.icon_menu_popular_tags,R.drawable.icon_menu_settings,R.drawable.icon_menu_about};

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
    }

    public static NavigationFragment newInstance() {
        NavigationFragment navigationFragment = new NavigationFragment();
        Bundle args = new Bundle();
        navigationFragment.setArguments(args);
        return navigationFragment;
    }

    @Override
    public View onCreateView(LayoutInflater inflater,
                             ViewGroup container,
                             Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.fragment_navigation_drawer, container, false);
        ButterKnife.bind(this, view);
        fillData();
        setAdapter();
        adapter.setSelected(0);
        return view;
    }

    private ArrayList<NavigationData> fillData() {
        ArrayList<NavigationData> navigationDataArrayList = new ArrayList<>();
        String array_navigation []= getResources().getStringArray(R.array.array_navigation);

        for (int i = 0; i <array_navigation.length ; i++) {
            NavigationData navigationData = new NavigationData();
            navigationData.setName(array_navigation[i]);
            navigationData.setDrawableId(array_icons[i]);
            navigationDataArrayList.add(navigationData);
        }

        return navigationDataArrayList;
    }

    private void setAdapter() {
        adapter = new NavigationAdapter(this);
        rvNavigation.setLayoutManager(new LinearLayoutManager(getActivity()));
        rvNavigation.setAdapter(adapter);

        adapter.refreshAdapter(fillData());
    }

    @Override
    public void onViewClick(int position) {
        Log.e(TAG,"View"+position);
        replaceFragment(position);
    }

    @Override
    public void onIconClick(int position) {
        Log.e(TAG,"Icon"+position);
        replaceFragment(position);
    }

    private void replaceFragment(int position)
    {
        ((NavigationActivity)getActivity()).replaceFragment(position);
        adapter.setSelected(position);
    }
}
```

**fragment_navigation.xml**

```bash
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    xmlns:tools="http://schemas.android.com/tools"
    android:orientation="vertical">

    <android.support.v7.widget.RecyclerView
        android:id="@+id/rvNavigation"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        tools:listitem="@layout/item_navigation"
        />

</LinearLayout>
```

I used RecyclerView, but we can easily customize as per application requirement and make related methods in NavigationFragment class.

**NavigationAdapter.java**

```bash
package com.example.navigationdrawerwithrecyclerview.adapter;

import android.support.annotation.Nullable;
import android.support.v7.widget.RecyclerView;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ImageView;
import android.widget.TextView;

import com.example.navigationdrawerwithrecyclerview.R;
import com.example.navigationdrawerwithrecyclerview.model.NavigationData;

import java.util.ArrayList;
import java.util.List;

import butterknife.BindView;
import butterknife.ButterKnife;
import butterknife.OnClick;

public class NavigationAdapter extends RecyclerView.Adapter<NavigationAdapter.ViewHolder> {

    private List<NavigationData> navigationDatas;
    private INavigation listener;

    public NavigationAdapter(INavigation listener) {
        navigationDatas = new ArrayList<>();
        this.listener = listener;
    }

    class ViewHolder extends RecyclerView.ViewHolder implements View.OnClickListener{

        @Nullable @BindView(R.id.tvNavigationName) TextView tvNavigationName;
        @Nullable @BindView(R.id.ivNavigation) ImageView ivNavigation;

        @OnClick(R.id.ivNavigation) void onClickIcon()
        {
            if(ivNavigation != null)
            listener.onIconClick(Integer.parseInt(ButterKnife.findById(ivNavigation,R.id.ivNavigation).getTag().toString()));
        }

        private ViewHolder(View itemView) {
            super(itemView);
            ButterKnife.bind(this, itemView);
            itemView.setOnClickListener(this);
        }

        @Override
        public void onClick(View view){
            listener.onViewClick(Integer.parseInt(view.getTag().toString()));
        }
    }

    @Override
    public NavigationAdapter.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View itemView = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.item_navigation, parent, false);

        return new NavigationAdapter.ViewHolder(itemView);
    }

    @Override
    public void onBindViewHolder(NavigationAdapter.ViewHolder holder, int position) {
        NavigationData navigationData = navigationDatas.get(position);
        if (holder.tvNavigationName != null) {
            holder.tvNavigationName.setText(navigationData.getName());
        }
        if (holder.ivNavigation != null) {
            holder.ivNavigation.setImageResource(navigationData.getDrawableId());
            holder.ivNavigation.setTag(position);
        }

        holder.itemView.setTag(position);
        holder.itemView.setBackgroundResource(navigationData.isSelected() ? R.color.ripple_color : android.R.color.transparent);
    }

    @Override
    public int getItemCount() {
        return navigationDatas.size();
    }

    public void refreshAdapter(ArrayList<NavigationData> data) {
        navigationDatas.clear();
        navigationDatas.addAll(data);
        notifyDataSetChanged();
    }

    public void setSelected(int position)
    {
        for (int i = 0; i < navigationDatas.size(); i++) {
            navigationDatas.get(i).setSelected(i == position);
        }

        notifyDataSetChanged();
    }
}
```

Check click events using Butterknife. I was facing the issue when found no default OnClickListener provided for Recyclerview. Finally I found a handy way to put click listeners for Recyclerview root view as well as any inner views.

**INavigation.java**

```bash
package com.example.navigationdrawerwithrecyclerview.adapter;

public interface INavigation {

    void onViewClick(int position);

    void onIconClick(int position);
}
```

I used interface to get click events in fragment or activity
So this is it! Let me know if you find any typo or improvement.

Download code @

[NavigationDrawerWithRecyclerView](https://github.com/TheFlash20/Androideverywhere-Resources)