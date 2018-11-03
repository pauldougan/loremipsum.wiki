# Creating Docker Image

Manually

```
docker build -t loremipsum .
```

there is an automated build that generated an image

https://hub.docker.com/r/dougapd/loremipsum/

# Run Docker Container

```
docker run -ti --rm -p 8080:80 dougapd/loremipsum
```
