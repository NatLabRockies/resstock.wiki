Download the OpenStudio installer from [openstudio.net](https://www.openstudio.net/). Then follow the instructions below for [Windows setup](#windows-setup) or [Mac setup](#mac-setup).

### Windows Setup

1. Install [Ruby](http://rubyinstaller.org/downloads/archives), making sure to use the [version compatible with OpenStudio](https://github.com/NREL/OpenStudio/wiki/OpenStudio-Version-Compatibility-Matrix). Add the ruby location to your PATH.
2. Run ```gem install bundler```. (If you get an error, you may have to issue the following: ```gem sources -r https://rubygems.org/``` followed by ```gem sources -a http://rubygems.org/```.)
3. Download DevKit at http://rubyinstaller.org/downloads/. Choose either the 32-bit or 64-bit version depending on which version of Ruby you installed. Run the installer and extract to a directory (e.g., C:\RubyDevKit). Go to this directory, run ```ruby dk.rb init```, modify the config.yml file as needed, and finally run ```ruby dk.rb install```.
4. Run ```bundler``` from the OpenStudio-BEopt directory. (If you get an error, the problem may be that `git` is not in your `PATH`.)

### Mac Setup

Install [Homebrew](https://brew.sh/) if you don't have it already.

Run `brew doctor`. It should give you, among other issues, a list of unexpected dylibs that you'll need to move for this to work such as:

```
Unexpected dylibs:
  /usr/local/lib/libcrypto.0.9.8.dylib
  /usr/local/lib/libcrypto.1.0.0.dylib
  /usr/local/lib/libcrypto.dylib
  /usr/local/lib/libklcsagt.dylib
  /usr/local/lib/libklcskca.dylib
  /usr/local/lib/libklcsnagt.dylib
  /usr/local/lib/libklcsrt.dylib
  /usr/local/lib/libklcsstd.dylib
  /usr/local/lib/libklcstr.dylib
  /usr/local/lib/libklmspack.0.1.0.dylib
  /usr/local/lib/libklmspack.0.dylib
  /usr/local/lib/libklmspack.dylib
  /usr/local/lib/libssl.0.9.8.dylib
  /usr/local/lib/libssl.1.0.0.dylib
  /usr/local/lib/libssl.dylib
  /usr/local/lib/libz.1.2.5.dylib
  /usr/local/lib/libz.1.2.6.dylib
  /usr/local/lib/libz.1.dylib
  /usr/local/lib/libz.dylib
```

Highlight and copy the list (without the header "Unexpected dylibs:). Run the following commands to move them to another location where they won't interfere.

```bash
mkdir ~/unused_dylibs
pbpaste | xargs -t -I % mv % ~/unused_dylibs
```

Install `rbenv` and required dependencies.

```bash
brew install openssl libyaml libffi rbenv
```

Initialize `rbenv` by running the command below and following the instructions to add the appropriate things to your `~/.bash_profile`.

```bash
rbenv init
```

Install the appropriate ruby version.

```bash
cd path/to/repo
rbenv install `cat .ruby-version`
```

Add the path to the install ruby libraries top the bottom of your `~/.bash_profile`

```bash
echo "export RUBYLIB=/Applications/OpenStudio-2.0.5/Ruby" >> ~/.bash_profile
echo "export ENERGYPLUS_EXE_PATH=\"/Applications/OpenStudio-2.1.0/EnergyPlus/energyplus-8.7.0\""
```

Install bundler and the libraries that bundler installs.

```bash
gem install bundler
bundle install
```

And finally

```bash
rake update_measures
```