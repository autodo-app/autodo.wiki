# Git usage

- Create a new branch off of `develop` called `release/X.X.X` where X.X.X is the version name
- Bump versions, do other pre-release prep
- Make a tag for the final commit that is ready to release, name it `X.X.X`
- Merge the release branch into `develop` and `master`.

# Bump Version Numbers

The `version` tag in `pubspec.yaml` needs updated to signal a new release. The primary component of the tag should be a [SemVer](https://semver.org/) version number of the form `X.X.X`, followed by the **versionCode** that is appended with a `+`. The versionCode is necessary for the Play Store to keep releases in the appropriate order.

# Misc Helpful Notes

https://flutter.dev/docs/deployment/android

need to use absolute path to keystore (*.jks) file otherwise the following error will occur:
https://stackoverflow.com/questions/23750259/certificate-chain-not-found-how-to-fix-and-publish-to-google-play-store