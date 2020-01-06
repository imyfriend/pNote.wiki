[Android Studio，使用技巧，问题记录和一些好用的插件](http://www.jianshu.com/p/e8d92dc3d806)

```
repositories {
        maven{ url 'http://maven.aliyun.com/nexus/content/groups/public/' }
        maven{ url 'https://maven.aliyun.com/repository/google' }
        jcenter(){ url 'http://jcenter.bintray.com/'}
        google()
        //jcenter()
    }

allprojects {
    repositories {
        maven{ url 'http://maven.aliyun.com/nexus/content/groups/public/' }
        maven{ url 'https://maven.aliyun.com/repository/google' }
        jcenter(){ url 'http://jcenter.bintray.com/'}
        google()
        //jcenter()
    }
}


```