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
- curl -sL https://gist.github.com/kylef/5c0475ff02b7c7671d2a/raw/621ef9b29bbb852fdfd2e10ed147b321d792c1e4/swiftenv-install.sh | bash
script:
- . ~/.swiftenv/init
- swift build
```

**NOTE**: *It will automatically install your Swift version found in `.swift-version`*.