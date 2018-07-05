1, [RxJava2Extensions](https://github.com/akarnokd/RxJava2Extensions):  
RxJava 2.x extra sources, operators and components and ports of many 1.x companion libraries.

2, [RxBinding](https://github.com/imyfriend/RxBinding):  
RxJava binding APIs for Android UI widgets from the platform and support libraries
* Platform bindings:  
compile 'com.jakewharton.rxbinding2:rxbinding:2.0.0'
* 'support-v4' library bindings:  
compile 'com.jakewharton.rxbinding2:rxbinding-support-v4:2.0.0'
* 'appcompat-v7' library bindings:  
compile 'com.jakewharton.rxbinding2:rxbinding-appcompat-v7:2.0.0'
* 'design' library bindings:  
compile 'com.jakewharton.rxbinding2:rxbinding-design:2.0.0'
* 'recyclerview-v7' library bindings:  
compile 'com.jakewharton.rxbinding2:rxbinding-recyclerview-v7:2.0.0'
* 'leanback-v17' library bindings:  
compile 'com.jakewharton.rxbinding2:rxbinding-leanback-v17:2.0.0'

3, [RxBus](https://github.com/imyfriend/RxBus):  
Event Bus By RxJava.
This is an event bus designed to allowing your application to communicate efficiently.
I have use it in many projects, and now i think maybe someone would like it, so i publish it.
RxBus support annotations(@produce/@subscribe), and it can provide you to produce/subscribe on other thread like MAIN_THREAD, NEW_THREAD, IO, COMPUTATION, TRAMPOLINE, IMMEDIATE, even the EXECUTOR and HANDLER thread, more in EventThread.
Also RxBus provide the event tag to define the event. The method's first (and only) parameter and tag defines the event type.

4, [RxAndroid](https://github.com/ReactiveX/RxAndroid):  
Android specific bindings for RxJava 2.
This module adds the minimum classes to RxJava that make writing reactive components in Android applications easy and hassle-free. More specifically, it provides a Scheduler that schedules on the main thread or any given Looper.

5, [RxAndroidSamples](https://github.com/imyfriend/RxAndroidSamples):  
最近学习了RxJava在android中的使用，关于RxJava是啥，为什么要用RxJava，好在哪，这里就不叙述了，如果想要了解请移步官方文档、大神文章。这里只是讲解一下RxJava中的操作符，以及项目中具体的使用场景。

因为学习了有20个操作符，可能一篇文章过于臃肿，所以打算写成系列文章，本文中所有的操作符使用，都写在了一个demo中，已上传至github

6, [RxLifecycle](https://github.com/trello/RxLifecycle):  
This library allows one to automatically complete sequences based on a second lifecycle stream.
This capability is useful in Android, where incomplete subscriptions can cause memory leaks.

7, [RxPermissions](https://github.com/imyfriend/RxPermissions):  
Android runtime permissions powered by RxJava2

8, [RxActivityResult](https://github.com/imyfriend/RxActivityResult):  
A reactive-tiny-badass-vindictive library to break with the OnActivityResult implementation as it breaks the observable chain.

9， [RxCache](https://github.com/imyfriend/RxCache):  
Reactive caching library for Android and Java

