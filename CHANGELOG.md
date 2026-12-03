## 1.2.2

* Android native SDK dependency upgraded to 1.3.1 (fixes update/maintenance screen opening in a separate task on Flutter apps, causing duplicate entries in the Recents screen)

## 1.2.1

* Raised minimum iOS deployment target to 15.0.

## 1.2.0

* Native core SDK dependency upgrade (breaking changes in core)
* Updated minimum Dart SDK requirement to 3.13.7 (security patch)
* Documentation updated

## 1.1.1

* iOS dependency version upgrade

## 1.1.0

* Added Swift Package Manager Support

## 1.0.3

* Minor improvements  and fixes

## 1.0.2

* iOS dependency version upgrade

## 1.0.1

* Dependencies and documentation upgrade.

## 1.0.0

* Dependencies upgrade

## 0.1.4

* Dependencies upgrade

## 0.1.3

* iOS dependency version upgrade

## 0.1.2

* iOS dependency version upgrade

## 0.1.1

* iOS dependency version upgrade

## 0.1.0

* Standardized the update alert response across platforms.

**Breaking Changes:**
* There are breaking changes in the sync method. Moving forward, the update response will be shared based on the respective Android and iOS platforms. Detailed changes to the properties are outlined below.

    * Replaced `androidBuildNumber` and `iOSBuildNumber` with `buildNumber`
    * Replaced `isAndroidUpdate` and `isIOSUpdate` with `isUpdateEnabled`
    * Replaced `isAndroidForcedUpdate` and `isIOSForcedUpdate` with `isForcedUpdate`
    * Replaced `androidMinBuildVersion` and `iosMinBuildVersion` with `minBuildVersion`
    * Replaced `androidUpdateLink` and `iosUpdateLink` with `updateLink`

## 0.0.4

* Provided common response for update alert and performance improvements

## 0.0.3

* Dependency version upgrade

## 0.0.2

* Improved documentation

## 0.0.1

* Initial Release
