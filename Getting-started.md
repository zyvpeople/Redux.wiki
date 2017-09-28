# Building

To check out and build the Redux source, issue the following commands:

```
git clone https://github.com/zyvpeople/Redux.git
cd Redux
./gradlew :reduxCore:build
```

In result you will get AAR file.
Also you need to add dependency of RxJava2 in your project:

```
compile 'io.reactivex.rxjava2:rxjava:2.0.8'
```