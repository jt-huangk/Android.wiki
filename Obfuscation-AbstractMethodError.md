### Background:

    apply the progurad for project

### Result:

    crash happens, and throw a exception like this:

    `java.lang.AbstractMethodError: abstract method "com.android.XXXXXXXX"`

### Reason:

the parent class has some abstract method, but when we implement its child, we have not keep these method in progurad file.
so when proguard the project, it will remove these implemented method in the code.

### Action:

just to keep its child class or keep the class which has the defined variable.

``-keep class com.android.XXXXXXXX.** { * ; }``