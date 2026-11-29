---
layout: default
title: "Custom images with docker."
date: 2026-11-28
---

The plot thickens. We are still learning and exploring. 
Today we are on a mission to package a HTML webpage into our Docker image and run it, enabling accessibility to other users.

*Let's go!*

Foremost, let's demistify all the jargon (see what I did there😁?).

***A Docker image** is basically a read-only blueprint of the application we intend to run while a **container** is the live, running or stopped process that is initiated from that image.

**A Dockerfile** is a plain text(with no extension) 'recipe' or step-by-step instructions that Docker uses to build the Docker image. *Images are immutable and therefore, once built, they maintain the state acquired during build regardless of changes made to the Dockerfile.(it retains the older copy instructions)*

A Dockerfile is especially important for consistency in production. Anyone with Docker can run the image generated from the dockerfile and get exactly what you built! Efficiency and consistency at its best *innit*? 

Now to the cool part! ☁☁☁

## Workspace(Where shall we store our files?)
We use the CLI to create a directory or folder specific to today's tasks.

`mkdir Day2 && cd Day2`

This command creates the folder and directs us into the newly created folder. Here we create a new file, "index.html" in nano text editor. The text file contains the code for our webpage.

`nano index.html`

![Index](6Index.html.png)

## Dockerfile
Now we need to prepare our recipe that tells Chef Docker how to build our container image. It reads and executes the instructions step by step.

We shall use nano once more.

`nano Dockerfile`

![Dockerfile](7nanodockerfile.png)

As we are creating this file, there are a few key commands that we employ. 

The `FROM` command defines the foundation that our image is built on. It is the starting template/pre-made setup on which we build on.
`COPY` moves files from my laptop to the container.
`EXPOSE` then tells Docker which network port my app listens on while inside the container. Since our protocol is http, natively our port will be port 80. This is not the local host port, since, remember, the container is an isolated process within my environment.💡

Thus, my specifications relate to my container.


## Docker image

Now that my recipe is ready, we shall now instruct Docker to build the image.

`sudo docker build -t my-apache-site`

![Image](9image.png)

Docker then reads the Dockerfile and downloads the base image from Docker Hub registry, copies the image and saves the final product.

## Container
Now that my image is up, I can use it to start my container. 

`docker run -d --name apache-day2 -p 8080:80 my-apache-site`

![Container](10container.png)

`docker run -d` creates the container from my image, my-apache-site and runs it in the background(eventually it prints out a random set of characters that's actually the container ID).

`--name apache-day2`gives my container a user-friendly name(because you know, who's got the time to memorize numbers assigned to several containers😁?)

`-p 8080:80`(port mapping). The format is -p HOST_PORT:CONTAINER_PORT. The container is still a closed off process that's ongoing within my environment. Since it holds details to a website that needs to be accessed by my users, I need to figure out how to give this access.

HOST_PORT replaced by 8080 is the designation for my host. Port mapping instructs it to forward anything that arrives on port 8080 to port 80 (CONTAINER_PORT) which is inside my container.
`my-apache-site`is the image name from which my container is referenced.

To verify the container status and port mapping, we run; `docker ps`. 
That's more like it.

![Status](11statuscheck.png)

## Welcome to my website!🙉
To the browser we go. http://localhost:8080

![Web](8mywebsite.png)

## Cleanup
Let's declutter and leave our house clean.

* First, we stop and remove the container;
`sudo docker stop apache-day2`
`sudo docker rm apache-day2`

![Container](12stop&removecontainer.png)

* Remove the image
`sudo docker rmi my-apache-site`

![Image](13removeimage.png)

* Verify that the steps were successful.
`sudo docker system prune -a -f`
![Verify](14cleanup.png)

## Conclusion
That was quite a ride. We created something amazing from scratch! (💃)

The most interesting bit was the exploration. The mental picture that formed in my mind as I visualized to understand how each component connects to the other. 





