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
- curl -sL https://gist.githubusercontent.com/kylef/5c0475ff02b7c7671d2a/raw/d1db86e02ec31e93c623d4632f8b229c8a8c1793/swiftenv-install.sh | bash
script:
- . ~/.swiftenv/init
- swift build
```

**NOTE**: *It will automatically install your Swift version found in the `.swift-version` file, or in the environment variable `SWIFT_VERSION`*.


##### Real world examples

- [Curassow](https://github.com/kylef/Curassow) - Tests against Linux and OS X