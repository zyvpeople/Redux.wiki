## Building

To check out and build the Redux source, issue the following commands:

```
git clone https://github.com/zyvpeople/Redux.git
cd Redux
./gradlew :reduxCore:build
```

In result you are able to add generated AAR file to you project. 

Also you need to:

1. Add dependency of RxJava

```
compile 'io.reactivex.rxjava2:rxjava:2.0.8'
```

2. Configure Kotlin in project