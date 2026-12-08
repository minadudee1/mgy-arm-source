# MGY ARM Auto Resume test checklist

This source package adds opt-in resume behavior. It does not claim that Android
or every device manufacturer will keep a CPU-heavy service alive in all cases.

## Expected behavior

- Pressing **START** stores the user's intent to mine.
- Swiping MGY ARM from Recents does not issue a Stop command. The miner service
  is declared `stopWithTask=false`, handles `onTaskRemoved()`, and returns
  `START_STICKY` so Android can recreate it after ordinary process reclamation.
- Rebooting the phone (or replacing the app package during an update) requests
  a restart only if the saved user intent is still START.
- Pressing **STOP** clears the saved intent. Reboot must not restart mining.
- A configured power rule that stops mining (including the 5% low-battery rule)
  clears the saved intent. The miner must not restart automatically afterward.

## Device test

1. Install the APK and open MGY ARM once. Android does not deliver boot
   broadcasts to an app that has never been launched after installation.
2. Press START and confirm the foreground notification appears and the pool
   reports this device's worker.
3. Swipe MGY ARM away from Recents. Confirm the notification and mining continue.
4. Reboot the phone. After Android finishes booting and the user unlocks the
   device, confirm MGY ARM attempts to resume and the notification returns.
5. Press STOP, reboot again, and confirm mining remains stopped.
6. Repeat while battery is at or below the configured threshold; auto-resume
   must be refused by the power rule.

## Platform limits

- Android Force stop (Settings > Apps > MGY ARM > Force stop) deliberately puts
  an app into the stopped state. Android does not allow its boot receiver to
  bypass that state; the user must open the app again.
- Some manufacturers require enabling Auto-start / background activity and
  allowing MGY ARM to run without battery optimization.
- Android can still kill CPU-intensive work under thermal, memory, power, or
  vendor policies. A sticky foreground service is best-effort, not a guarantee.
- The current build script targets Android API 33. If the target SDK is raised
  to 35+, Android 15+ prohibits starting a `dataSync` foreground service from
  `BOOT_COMPLETED`; the service type and boot-resume design must be revisited
  before changing that target.
