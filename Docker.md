Add the following lines to your Dockerfile. This was tested on Ubuntu 15.10.

    # Install swiftenv
    RUN apt-get -qy install clang libicu-dev build-essential
    RUN mkdir -p /usr/local
    RUN git clone https://github.com/kylef/swiftenv.git /usr/local/swiftenv
    ENV SWIFTENV_ROOT /usr/local/swiftenv
    ENV PATH $SWIFTENV_ROOT/bin:$SWIFTENV_ROOT/shims:$PATH
    
Ensure that `.swift-version` was copied to the destination and that `WORKDIR` has been set.

    RUN swiftenv install
    RUN swift --version