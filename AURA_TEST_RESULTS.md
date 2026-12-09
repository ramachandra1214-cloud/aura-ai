# AURA test results

## Unit tests

Not run yet in this session. Planned command:

```
./gradlew :app:testDebugUnitTest --no-daemon --stacktrace
```

CI notes four known failures caused by the test scratch directory being inside
the checkout (`GitCommandTest` x2, `ProjectOverviewTest`, `UnboundedFileFsTest`).
They will be reproduced and triaged here.

## Build verification

No APK produced yet. See `AURA_BUILD_STATUS.md`.
