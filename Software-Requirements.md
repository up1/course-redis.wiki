# List of softwares
* [Docker](https://www.docker.com/products/docker-desktop/)
* [VS Code](https://code.visualstudio.com/)
* [Redis insight](https://redis.io/docs/latest/operate/redisinsight/)

## Check your docker is running ?
```
$docker version

Client:
 Version:           25.0.4-rd
 API version:       1.44
 Go version:        go1.21.8
 Git commit:        c4cd0a9
 Built:             Fri Mar  8 09:09:46 2024
 OS/Arch:           darwin/arm64
 Context:           desktop-linux

Server: Docker Desktop 4.38.0 (181591)
 Engine:
  Version:          27.5.1
  API version:      1.47 (minimum version 1.24)
  Go version:       go1.22.11
  Git commit:       4c9b3b0
  Built:            Wed Jan 22 13:41:25 2025
  OS/Arch:          linux/arm64
  Experimental:     false
 containerd:
  Version:          1.7.25
  GitCommit:        bcc810d6b9066471b0b6fa75f557a15a1cbf31bb
```

## Download Redis with Docker
```
$docker image pull redis:7.4.2

7.4.2: Pulling from library/redis
d51c377d94da: Pull complete 
ee8be9135819: Pull complete 
588ff5b1957c: Pull complete 
507ad0ab32f2: Pull complete 
171f85931ecd: Pull complete 
135541f93cfd: Pull complete 
4f4fb700ef54: Pull complete 
673ef6dcec52: Pull complete 
Digest: sha256:6aafb7f25fc93c4ff74e99cff8e85899f03901bc96e61ba12cd3c39e95503c73
Status: Downloaded newer image for redis:7.4.2
docker.io/library/redis:7.4.2
```