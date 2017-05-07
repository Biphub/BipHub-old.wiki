# Setting up with Docker (Recommended)

Biphub-core comes with docker-compose files to automatically generate development environment for you with ease. Before you do that, you must have follow requirements ready on your computer.

## Requirements

### 1. Docker, Docker Compose and Docker Machine (Possibly)
Please read [Docker installation](https://docs.docker.com/engine/installation/) for further information. If you are a Windows or Mac user, you can easily install it using Docker Toolbox or Docker for Windows (Mac) installer. My favourite way to install it is using [Chocolatey](https://chocolatey.org/) or [homebrew](https://brew.sh/). 

### 2. Installing VM on Windows users and Mac users

If you are a Windows user and do not have [Hyper-V](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v), please go ahead and install [Oracle Virtualbox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html). 


### 3. Powershell users requirements
If you want to use Docker on powershell, it is important to enable ``` COMPOSE_CONVERT_WINDOWS_PATHS ``` so Docker can covert Windows path (e.g. C://Users/xxx/) to Linux compatible path (e.g. //c/Users/xxx). Open up Powershell as Admin and type
```
$env:COMPOSE_CONVERT_WINDOWS_PATHS=1
```

### 4. Create a Docker Machine

Creating a Docker Machine enables Windows and Mac users to run Docker on Linux VM environment because Docker cannot natively run on Windows or Mac. You can read up more about [https://docs.docker.com/machine/reference/create/](docker-machine) here.

```
docker-machine create --driver virtualbox --virtualbox-memory "2048"
```

Above command is going to create a Docker Machine called "default" running on Virtualbox with 2048 memory.

### Attaching Powershell or Bash to "default" docker-machine

For Powershell users
```
docker-machine env --shell powershell default | Invoke-Expression
```

For CMD Shell users
```
docker-machine env --shell cmd default
```

