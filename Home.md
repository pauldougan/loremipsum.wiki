# Creating Docker Image

Manually

```
docker build -t loremipsum .
```

there is also an automated build that generates an image

https://hub.docker.com/r/dougapd/loremipsum/

# Pull Docker Container

```
docker pull dougapd/loremipsum
```

# Run Docker Container

```
docker run -ti --rm -p 8080:80 dougapd/

# Test

```
curl http://localhost:8080/loremipsum.txt
```

