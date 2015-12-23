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
- curl -sL https://gist.github.com/kylef/5c0475ff02b7c7671d2a/raw/39d445f2a333d2c0a55de2fd9ba0114d93332287/swiftenv-install.sh | bash
script:
- . ~/.swiftenv/init
- swift build
```

**NOTE**: *It will automatically install your Swift version found in the `.swift-version` file, or in the environment variable `SWIFTENV_VERSION`*.


##### Real world examples

- [Curassow](https://github.com/kylef/Curassow) - Tests against Linux and OS X