Swiftenv can easily be installed on Travis CI. A minimal travis file that works on both OS X and Linux can be found at:

```yaml
os:
- linux
- osx
language: generic
sudo: required
dist: trusty
osx_image: xcode7.2
install:
- eval "$(curl -sL https://gist.githubusercontent.com/kylef/5c0475ff02b7c7671d2a/raw/fa5300ae2764f7c8b3c4d835f2d14d7cc3ab1ebf/swiftenv-install.sh)"
script:
- swift build
```

**NOTE**: *It will automatically install your Swift version found in the `.swift-version` file, or in the environment variable `SWIFT_VERSION`*.


##### Real world examples

- [Curassow](https://github.com/kylef/Curassow) - Tests against Linux and OS X