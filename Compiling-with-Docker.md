#### 1. Download / install the required software
* [Windows Docker](https://docs.docker.com/docker-for-windows/install/)
* [Linux Docker](https://docs.docker.com/install/linux/docker-ce/binaries/), or use a package manager of your distribution.
* [Git](https://git-scm.com/download/win)

#### 2. Download the source code
`$ git clone --recursive https://github.com/aspiraboo/3884.git`

#### 3. Build Project
Open your favorite terminal and execute the code below:<br>
`$ cd 3884`<br>
`$ docker build --tag=rev3884 .`

#### 4. Run Project
If everything is correct on docker build, execute this code on terminal:<br>
`$ docker run --rm -d -p 7171:7171/tcp -p 7172:7172/tcp rev3884:latest`

#### 5. References
[Docker Documentation](https://docs.docker.com/)