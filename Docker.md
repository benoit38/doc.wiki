# Installation
raspberry pi docker installation: https://dev.to/elalemanyo/how-to-install-docker-and-docker-compose-on-raspberry-pi-1mo

ssh user@server-name



docker installation: follow URL
------------------
add current user in the docker group:
sudo usermod -aG docker [user_name]

docker usage:
-------------
docker version
docker images

image creation:
dockerfile example
FROM node
WORKDIR /app
COPY index.js /app
CMD node index.js

docker build . -t pi/hello (tag the image with a name - more convenient than image id)

docker images
REPOSITORY       TAG       IMAGE ID       CREATED          SIZE
benoit38/repo1   hello     2115889184b2   46 minutes ago   790MB

docker run pi/hello (or image id read from docker images)

docker pull node (around 3mn to download!)

docker pull dgraph/dgraph:latest


docker hub (container registry - public or private):
docker push benoit38/repo1:tagname 