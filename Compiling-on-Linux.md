### 1. Install the required software

The following command will install Git, CMake, a compiler and the libraries used by The Forgotten Server.

Git will be used to download the source code, and CMake will be used to generate the build files.
<pre>
$ apt-get install autoconf build-essential pkg-config automake libboost-all-dev libgmp3-dev libxml2-dev liblua5.1-0-dev libmysqlclient-dev libssl-dev libsqlite3-dev
</pre>
### 2. Download the source code
`$ git clone --recursive https://github.com/aspiraboo/3884.git`

### 3. Generate the build files
`$ cd forgottenserver`<br>
`$ mkdir build && cd build`<br>
`$ cmake ..`

### 4. Build
`$ make`