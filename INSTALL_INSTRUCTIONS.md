# Сборка и установка подписанной версии

## Требования

- JDK 21 (например, `C:\Users\<user>\.jdks\corretto-21.0.13`).
  JDK 25 с текущими Gradle 8.14.3 / AGP 8.11.0 не используется.
- Android SDK, путь указан в `local.properties` (`sdk.dir`).
- Параметры подписи в `local.properties`:

```properties
KEYSTORE_FILE=C:/Users/<user>/.keystores/byedpi-x-tg/release.jks
KEYSTORE_PASSWORD=...
KEY_ALIAS=byedpi
KEY_PASSWORD=...
```

## Сборка

PowerShell:

```powershell
$env:JAVA_HOME='C:\Users\<user>\.jdks\corretto-21.0.13'
.\gradlew.bat :app:assembleRelease
```

Готовые APK:

```text
app/build/outputs/apk/release/app-universal-release.apk
app/build/outputs/apk/release/app-arm64-v8a-release.apk
app/build/outputs/apk/release/app-armeabi-v7a-release.apk
app/build/outputs/apk/release/app-x86-release.apk
app/build/outputs/apk/release/app-x86_64-release.apk
```

Для телефона обычно подходит `app-arm64-v8a-release.apk` или
`app-universal-release.apk`.

## Установка

```powershell
adb install -r app\build\outputs\apk\release\app-universal-release.apk
```

Если установленная ранее версия подписана другим ключом, Android откажет
с `INSTALL_FAILED_UPDATE_INCOMPATIBLE`. В этом случае удалите старую версию:

```powershell
adb uninstall io.github.ewenloy.byedpixtg
```

и установите APK заново.

## Проверка подписи

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\build-tools\36.0.0\apksigner.bat" `
  verify --print-certs app\build\outputs\apk\release\app-universal-release.apk
```

Ожидаемый сертификат: `CN=CheetahBaris, O=ByeByeDPI x TG, C=RU`.
