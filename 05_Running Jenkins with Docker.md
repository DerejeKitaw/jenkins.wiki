1. go to [docker](https://hub.docker.com/_/jenkins/) for How to use this image

2. Install [docker](https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac)

3. run jenkin docker

```bash
docker run -p 8090:8080 -p 50000:50000 jenkins

8090 - is the port. 8080 is already used in the local jenkins

you can add jenkin version

docker run -p 8090:8080 -p 50000:50000 jenkins:2.73.1
```

4. Go to http://localhost:8090/ to see jenkins. Use the password generated to log-in

5. Running jenkins in a docker help to run different versions at the same time.