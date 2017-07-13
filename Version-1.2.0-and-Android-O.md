Version 1.2.0 is currently in [development](https://github.com/evernote/android-job/tree/dev-1.2) and will support all features from [Android O](https://developer.android.com/preview/index.html). If you test your app on an Android O preview build, please give the new version a try. It contains a few new features, which will ease the compatibility with the new [background execution limits](https://developer.android.com/preview/features/background.html).

Although this version is marked as alpha, we don't expect any major changes in the final version. Compatibility between the alpha and the final version will be guaranteed. 

## Setup

```groovy
dependencies {
    compile 'com.evernote:android-job:1.2.0-alpha2'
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
A new `startNow()` method was added to start jobs immediately. Such a job is similar to an exact job, e.g. there are no additional parameters to specify. Compared to implementing your own `Service` class, `startNow()` is simpler to setup, since the acquisition of a wake lock is automatic and the job can also be rescheduled. The transient bundle makes a lot of sense in this implementation.
```java
new JobRequest.Builder("tag")
        .startNow()
        .setBackoffCriteria(4_000, JobRequest.BackoffPolicy.LINEAR)
        .build()
        .schedule();
```

### New job requirements
The new network type [METERED](https://developer.android.com/reference/android/app/job/JobInfo.html#NETWORK_TYPE_METERED) is supported with all API levels. You are also now able to require "sufficient battery" and/or "sufficient storage" before a Job can be run.
```java
new JobRequest.Builder("tag")
        .setExecutionWindow(40_000L, 50_000L)
        .setRequiredNetworkType(JobRequest.NetworkType.METERED)
        .setRequiresStorageNotLow(true)
        .setRequiresBatteryNotLow(true)
        .build()
        .schedule();
```

### Add helper class to run jobs daily
A common scenario is to run a job once day. This couldn't be implemented easily with a periodic job, because the the first period needs to be delayed and the interval shouldn't shift. The new helper class `DailyJob` should ease the setting up of such jobs.
```java
public class DailySyncJob extends DailyJob {

    public static final String TAG = "DailySyncJob";

    public static void schedule() {
        if (!JobManager.instance().getAllJobRequestsForTag(TAG).isEmpty()) {
            // job already scheduled, nothing to do
            return;
        }
        
        JobRequest.Builder builder = new JobRequest.Builder(TAG).setRequiredNetworkType(JobRequest.NetworkType.UNMETERED);
        
        // run job between 11pm and 6am
        DailyJob.schedule(builder, TimeUnit.HOURS.toMillis(23), TimeUnit.HOURS.toMillis(6));
    }

    @NonNull
    @Override
    protected DailyJobResult onRunDailyJob(Params params) {
        // do something
        return DailyJobResult.SUCCESS;
    }
}
```

### Custom logger
You can use the `JobConfig` class to add a custom logger and to disable logging.
```java
// disable logcat
JobConfig.setLogcatEnabled(false);

// custom logger
JobConfig.addLogger(new JobLogger() {
    @Override
    public void log(int priority, @NonNull String tag, @NonNull String message, @Nullable Throwable t) {
        Log.println(priority, tag, message);
        }
    });
```

### API changes
Only minor changes were made and shouldn't affect most apps.
* Deprecated methods were removed.
* Remove `setPersisted()` method. This didn't work reliably and jobs were persisted nonetheless. The library will run your job in all cases and reschedule them when necessary. The only exception are transient jobs (see above). So a job is either persisted by default or transient - a job is considered to be transient if you pass in a transient `Bundle`. 
* The `JobManager.Config` class was renamed to `JobConfig` to make it possible to change settings before the `JobManager` is created. Most apps don't need to make any changes. This is only useful for testing purposes.
* Remove `startWakefulService()` from the `Job` class. This isn't needed anymore with the new `JobIntentService` class from the support library.