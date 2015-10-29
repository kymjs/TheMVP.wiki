怎样从架构级别去搭建一个app应用，怎样让他应对日益更改的界面与业务逻辑？       
今天为大家讲述一种在Android上实现MVP模式的方法。也是我从新项目中总结出来的一种新的架构模式，大家可以查看我的TheMVP项目：https://github.com/kymjs/TheMVP    

##为什么需要MVP
关于什么是MVP，网上已经有很多的讲解，你可以自行搜索，这里就只讲讲为什么需要MVP。   
越小的东西，bug越少，越容易debug，更好测试，我相信这一点大家是都赞同的。在MVP模式下，View和Model是完全分离没有任何直接关联的(比如你在View层中完全不需要导Model的包，也不应该去关联它们)。      
在Android开发中，Activity并不是一个标准的MVC模式中的Controller，它的首要职责是加载应用的布局和初始化用户界面，并接受并处理来自用户的操作请求，进而作出响应。随着界面及其逻辑的复杂度不断提升，Activity类的职责不断增加，以致变得庞大臃肿。    

##现有MVP方案的问题
GitHub上有一个开源项目[```androidmvp```](https://github.com/antoniolg/androidmvp)，其思想是通过将Activity或Fragment看做View，并单独采用has...a...关系包含一个Presenter类的方式实现的，这是一种可行的技术方案。    
但是在用的时候会出现一些问题：    
1. 例如当应用进入后台且内存不足的时候，系统是会回收这个Activity的。通常我们都知道要用```OnSaveInstanceState()```去保存状态，用```OnRestoreInstanceState()```去恢复状态。 但是在我们的MVP中，View层是不应该去直接操作Model的，这样做不合理，同时也增大了M与V的耦合。     
2. 界面复用问题。通常我们在APP最初版本中是无法预料到以后会有什么变动的，例如我们最初使用一个Fragment去作为界面的显示，后来在版本变动中发现这个Fragment越来越庞大，而Fragment的生命周期又太过复杂造成很多难以理解的BUG，我们需要把这个界面放到一个Activity中实现。这时候就麻烦了，要把Fragment转成Activity，这可不仅仅是改改类名的问题，更多的是一大堆生命周期需要去修改。    
3. Activity本身就是Android中的一个Context。不论怎么去封装，都难以避免将业务逻辑代码写入到其中。      

##问题的解决
既然知道了这些问题，我们的解决办法自然是不要将Activity作为View层而去单独包含Presenter类进来。反过来，我们将Activity(Fragment)作为Presenter层的代码，包含一个View层的类来。如果你同时是一名IOS开发者，你一定会很熟悉，这不就是ViewController和APPDelegate吗。    
使用Activity作为Presenter的优点就在于，可以原封不动的使用Activity本身的生命周期逻辑，而不需要强加给另一个包含类，甚至记忆额外自定义的生命周期。     
而同时作为独立的View层，我们的视图可以原封不动的传递给Presenter(不管是Activity或者Fragment)，而不需要改任何代码。对于一个开发团队，完全可以将View层的东西交给一个人编写，而将业务实现交给另一个人编写。而P和V这之间的视图变幻，只需要通过Presenter层的一个ViewDelegate代理对象来完成就够了。     

##原理介绍与代码说明
与传统androidMVP不同(原因上文已经说了)，TheMVP使用Activity作为Presenter层来处理代码逻辑，通过让Activity包含一个ViewDelegate对象来间接操作View层对外提供的方法，从而做到完全解耦视图层。如下图：    
![TheMVP架构图](http://kymjs.com/images/blog_image/20151029_1.png)     

要将Activity作为Presenter来写，需要让View变得可复用，必须解决的一个问题就是setContentView()如何调用，因为它是Activity(Fragment有类似)的方法。     
我们需要把视图抽离出来独立实现。可以定义一个接口，来限定View层必须实现的方法，例如：

```java
public interface IDelegate {
    void create(LayoutInflater i, ViewGroup v, Bundle b);
    View getRootView();
}
```

首先通过inflater一个布局，将这个布局转换成View，再用getRootView()方法把这个View返回给Presenter层，让setContentView(view)去调用，这样就实现了rootView的独立。    
在Presenter层，我们的实现应该是：
```java
protected void onCreate(Bundle savedInstanceState) {
    //获取到视图层对象
    IDelegate viewDelegate = xxx;
    //让视图层初始化
    viewDelegate.create(getLayoutInflater(), null, savedInstanceState);
    //拿到初始化以后的rootview，并设置content
    setContentView(viewDelegate.getRootView());
}
```

##让MVP变得好用

####使用泛型解耦
现在我们是实现了View与Presenter的解耦，在onCreate中包含了一个接口对象来实现我们固定的一些必须方法。但是又引入了问题：一些特定方法没办法引用了。比如某个界面的设值、界面中控件的修改显示逻辑对P层的接口，我们的接口对象必须强转成具体子类才能调用。     
我们可以通过泛型来解决直接引用具体对象的问题。这样我们就可以在运行时确定一个Presenter中所引用的Delegate的具体类型。例如： 
```java
public abstract class ActivityPresenter<T extends IDelegate> extends Activity {
    protected T viewDelegate;

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        viewDelegate = getDelegateClass().newInstance();
    }

    protected abstract Class<T> getDelegateClass();
}
```

这样我们在ActivityPresenter的继承类中就可以通过动态设置getDelegateClass()的返回值来确定Delegate的具体类型了。        

####注解初始化控件
遗憾的是没办法使用编译时注解绑定控件，例如Butterknife；但仅仅是不能初始化控件，注解设置点击依旧可用。    
当然，解决办法也是有的：TheMVP使用泛型类的传统findViewById()    
```java 
public <T extends View> T bindView(int id) {
    T view = (T) mViews.get(id);
    if (view == null) {
        view = (T) rootView.findViewById(id);
        mViews.put(id, view);
    }
    return view;
}

public <T extends View> T get(int id) {
    return (T) bindView(id);
}
```

####设置监听
同时你也可以一次对多个控件设置监听事件    
```java
//同时对button1,button2,button3设置监听器listener    
viewDelegate.setOnClickListener(listener, R.id.button1, R.id.button2, R.id.button3);
```

##使用TheMVP的简单Demo
* 完整的Demo源码已经提交在了项目中，你可以在[这里查看](https://github.com/kymjs/TheMVP)，运行名为demo的module。    
这里仅取一个简单的示例。首先是View层的实现    
```java
public class SimpleDelegate extends AppDelegate {
    @Override
    public int getRootLayoutId() {
        return R.layout.delegate_simple;
    }

    @Override
    public void initWidget() {
        super.initWidget();
        TextView textView = get(R.id.text);
        textView.setText("在视图代理层创建布局");
    }

    public void setText(String text) {
        //get(id)等同于bindview(id)，从上文就可以看到了，get方法调用了bindview方法
        TextView textView = get(R.id.text);
        textView.setText(text);
    }
}
```

接着是Presenter层的实现
```java
/**
 * 在这里做业务逻辑操作，通过viewDelegate操作View层控件
 */
public class SimpleActivity extends ActivityPresenter<SimpleDelegate> implements OnClickListener {

    @Override
    protected Class<SimpleDelegate> getDelegateClass() {
        return SimpleDelegate.class;
    }

    /**
     * 在这里写绑定事件监听相关方法
     */
    @Override
    protected void bindEvenListener() {
        super.bindEvenListener();
        viewDelegate.get(R.id.button1).setOnClickListener(this);
    }

    @Override
    public void onClick(View v) {
        switch (v.getId()) {
            case R.id.button1:
                viewDelegate.setText("你点击了button");
                break;
        }
    }
}
```

##参考文章
[《MVC, MVP, MVVM比较以及区别》](http://www.cnblogs.com/JustRun1983/p/3727560.html)作者[Justrun](http://weibo.com/1439307110/profile?s=6cm7D0)    
[android实现MVP的新思路](https://github.com/bboyfeiyu/android-tech-frontier/tree/master/androidweekly/%E4%B8%80%E7%A7%8D%E5%9C%A8android%E4%B8%AD%E5%AE%9E%E7%8E%B0MVP%E6%A8%A1%E5%BC%8F%E7%9A%84%E6%96%B0%E6%80%9D%E8%B7%AF)译者[FTExplore](https://github.com/FTExplore)    