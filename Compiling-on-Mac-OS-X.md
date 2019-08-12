### 1. Install the required software
#### 1.1. Installing Homebrew
Homebrew is a package manager for Mac OS X. It uses formulae scripts to compile the software on your system. If you already have Homebrew installed, you can skip this step.

Open a Terminal window and run:
<pre>
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
</pre>
#### 1.2. Installing software and libraries
The following command will install Git, CMake and the libraries used by The Forgotten Server.

Git will be used to download the source code, and CMake will be used to generate the build files.
<pre>
$ brew install git cmake boost lua pugixml libiodbc mysql-connector-c sqlite libpq pkg-config cryptopp
</pre>
### 2. Download the source code
<pre>
$ git clone --recursive https://github.com/aspiraboo/3884.git
</pre>
### 3. Generate the build files
<pre>
$ cd 3884
$ mkdir build; cd build
$ cmake ..
</pre>
### 4. Build
<pre>
$ make
</pre>