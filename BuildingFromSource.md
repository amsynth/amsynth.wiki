## Build dependencies

In order to successfully compile amsynth you will need the following development packages installed:
  * Autoconf, automake, and the GNU Autoconf Archive
  * GTK 2.20.0 or later
  * GNU gettext & intltool
  * GNU make
  * pandoc

The following packages are optional but recommended:
  * liblo and DSSI (optional)
  * JACK (optional) for audio output
  * ALSA (optional) for midi & audio
  * LASH (optional)
  * libsndfile (optional) for the .WAV file output ability

On Debian-based systems, you can install the required packages with the following command:

    sudo apt-get install \
        autoconf autoconf-archive automake libtool pkg-config libgtk2.0-dev \
        libjack-jackd2-dev libasound2-dev liblash-compat-dev dssi-dev liblo-dev \
        intltool pandoc autopoint

## Build & Install

    tar -xzvf amsynth-1.10.0.tar.gz
    cd amsynth-1.10.0
    ./configure
    make
    sudo make install

## Build & Install from Git repository

    git clone https://github.com/amsynth/amsynth.git
    cd amsynth
    ./autogen.sh
    ./configure
    make
    sudo make install

----

## Build on FreeBSD / TrueOS

Install GNU make (`gmake`) and use instead of BSD make, otherwise you will get the following build error:
```
make: don't know how to make data/amsynth.appdata.xml. stop
```

----

## Build on Mac OS X

First, install gtk and other dependencies using [homebrew](http://brew.sh/)

    PKG_CONFIG_PATH=/opt/X11/lib/pkgconfig ./configure --with-lv2=no CFLAGS='-g -O0' \
        LDFLAGS='-framework CoreFoundation -framework CoreAudio -framework CoreMIDI'
