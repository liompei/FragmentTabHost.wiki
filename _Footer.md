## MainActivity

public class MainActivity extends AppCompatActivity {

    private FragmentTabHost fragmentTabHost;
    private LayoutInflater inflater;
    private List<Tabs> tabsList = new ArrayList<>(4);  //用于储存每个标签内容,4表示创建4个tabList对象

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        initTabs();
    }

    private void initTabs() {
        //首先是Tabs的四个对象
        Tabs tabs1 = new Tabs(R.string.tab_1, R.mipmap.ic_launcher, Fragment_1.class);
        Tabs tabs2 = new Tabs(R.string.tab_2, R.mipmap.ic_launcher, Fragment_2.class);
        Tabs tabs3 = new Tabs(R.string.tab_3, R.mipmap.ic_launcher, Fragment_3.class);
        Tabs tabs4 = new Tabs(R.string.tab_4, R.mipmap.ic_launcher, Fragment_4.class);

        //将4个Tabs对象添加到List中
        tabsList.add(tabs1);
        tabsList.add(tabs2);
        tabsList.add(tabs3);
        tabsList.add(tabs4);

        inflater = LayoutInflater.from(this);
        fragmentTabHost = (FragmentTabHost) findViewById(R.id.tabHost);
        fragmentTabHost.setup(this, getSupportFragmentManager(), R.id.mainContent);  //表示主内容的视图为定义的fragment内的视图

        for (Tabs tab : tabsList) {
            //分别设置
            TabHost.TabSpec tabSpec = fragmentTabHost.newTabSpec(getString(tab.getTitle()));
            tabSpec.setIndicator(buildTabs(tab));
            fragmentTabHost.addTab(tabSpec, tab.getFragment(), null);
        }
        fragmentTabHost.getTabWidget().setShowDividers(LinearLayout.SHOW_DIVIDER_NONE);  //去掉分割线
        fragmentTabHost.setCurrentTab(0);  //默认选择第一个

    }

    //传入一个Tabs对象,返回一个View
    private View buildTabs(Tabs tabs) {
        View view = inflater.inflate(R.layout.tabsindicator, null);
        ImageView imageView = (ImageView) view.findViewById(R.id.tab_icon);
        TextView textView = (TextView) view.findViewById(R.id.tab_text);

        //设置图片和文字
        imageView.setBackgroundResource(tabs.getIcon());
        textView.setText(tabs.getTitle());

        return view;
    }
}



## MainActivity相关布局
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context="blm.newandroid.com.fragmenttabhost.MainActivity">

    <FrameLayout
        android:id="@+id/mainContent"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1">

    </FrameLayout>

    <android.support.v4.app.FragmentTabHost
        android:id="@+id/tabHost"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <FrameLayout
            android:id="@+id/tabContent"
            android:layout_width="0dp"
            android:layout_height="0dp">

        </FrameLayout>
    </android.support.v4.app.FragmentTabHost>
</LinearLayout>

## Class 标签类 
public class Tabs {
    private int title;
    private int icon;
    private Class fragment;

    public Tabs(int title, int icon, Class fragment) {
        this.title = title;
        this.icon = icon;
        this.fragment = fragment;
    }

    public int getTitle() {
        return title;
    }

    public void setTitle(int title) {
        this.title = title;
    }

    public int getIcon() {
        return icon;
    }

    public void setIcon(int icon) {
        this.icon = icon;
    }

    public Class getFragment() {
        return fragment;
    }

    public void setFragment(Class fragment) {
        this.fragment = fragment;
    }
}

##不可缺的tabsindicator

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_gravity="center"
    android:gravity="center"
    android:orientation="vertical"
    android:paddingBottom="3dp"
    android:paddingTop="3dp">

    <ImageView
        android:id="@+id/tab_icon"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />


    <TextView
        android:id="@+id/tab_text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="2dp"
        android:textColor="@color/tab_text_selector" />
</LinearLayout>

##主要就是这些,还有标签的四个Fragment可以自己定义,如果需要可以下载看一下