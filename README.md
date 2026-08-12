# Modern Android Development

Pet project for studying Android development.

## Run

```powershell
.\gradlew.bat :app:assembleDebug
```

Open the project in Android Studio and run the `app` configuration on an emulator or device.

## Gradle Network Note

The project uses the standard Android repositories: Google Maven and Maven Central. If Android Studio shows `Unknown host 'repo.maven.apache.org'`, keep Gradle offline mode disabled and check DNS, VPN, firewall, or proxy settings.

If you are behind a proxy, configure it in the global Gradle file at `%USERPROFILE%\.gradle\gradle.properties`, not in this repository.
