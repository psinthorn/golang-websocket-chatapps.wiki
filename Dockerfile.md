# Dockerfile References: https://docs.docker.com/engine/reference/builder/


// Start from golang v1.11 or use :alpine base image
// FROM golang:1.11

**FROM golang:alpine**



// Add Maintainer Info

**LABEL maintainer="Sinthorn Pradutnam <psinthorn@gmail.com>"**



// Set the Current Working Directory inside the container

**WORKDIR $GOPATH/src/github.com/psinthorn/chatthai**



// Copy everything from the current directory to the PWD(Present Working Directory) inside the container

**COPY . .**



// Download all the dependencies
// https://stackoverflow.com/questions/28031603/what-do-three-dots-mean-in-go-command-line-invocations

**RUN go get -d -v ./...**



// Install the package

**RUN go install -v ./...**



// This container exposes port 8080 to the outside world (or let config ports at docker-compose file instead)

// EXPOSE 8080



// Run the executable

**CMD ["chatthai"]**

