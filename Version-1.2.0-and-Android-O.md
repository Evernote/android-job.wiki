Version 1.2.0 is currently in [development](https://github.com/evernote/android-job/tree/dev-1.2) and will support all features from [Android O](https://developer.android.com/preview/index.html). If you test your app on an Android O preview build, please give the new version a try. It contains a few features, which will ease the compatibility with the new [background execution limits](https://developer.android.com/preview/features/background.html).

Please use this version only for internal testing. Until Android O isn't ready, this preview isn't intended for production builds.

## Setup

```groovy
dependencies {
    compile 'com.evernote:android-job:1.2.0-alpha1'
}
```

## Notable changes
### Transient Bundle
The new version will support the [transient Bundle](https://developer.android.com/reference/android/app/job/JobInfo.Builder.html#setTransientExtras(android.os.Bundle)) with all APIs. It's not guaranteed that a transient Job will run, but if the time frame until the job starts is short, then you can use this feature to pass in a real `Bundle`. 
```java
Bundle bundle = new Bundle();
bundle.putString("key", "value");

new JobRequest.Builder("tag")
        .setExecutionWindow(40_000L, 50_000L)
        .setTransientExtras(bundle)
        .build()
        .schedule();
```

### Start jobs immediately
A new `startNow()` method was added to start jobs immediately. Such a job is similar to an exact job, e.g. it's not allowed to specify any requirements. Compared to implementing your own `Service` class, immediately starting jobs are easier to setup, acquire a wake lock automatically and can be rescheduled. Especially here the transient bundle feature makes sense.
```java
new JobRequest.Builder("tag")
        .startNow()
        .setBackoffCriteria(4_000, JobRequest.BackoffPolicy.LINEAR)
        .build()
        .schedule();
```

### API changes
Only minor changes were made and shouldn't affect most apps.
* Deprecated methods were removed.
* Remove `setPersisted()` method. This didn't work reliable and jobs were persisted nonetheless. The library will run your job in all cases and reschedule them when necessary. The only exception are transient jobs (see above). So a job is either persisted by default or transient, if you pass in a transient `Bundle`. 
* The `JobManager.Config` class was renamed to `JobConfig` to make it possible to change settings before the `JobManager` is created. Most apps don't need to make any changes. This is only useful for testing purposes.