# Setup
## GRR Server
### Docker
There is a base docker image available which makes setup for testing out GRR incredibly simple. 
1. Make sure your apt library is up to date and install docker.

> `sudo apt-get update`

> `sudo apt-get install docker.io`


2. After docker has finished installing pull the GRR image.

> `sudo docker pull grrdocker/grr:latest`

3. Once the pull has been completed, initialize the image with docker run to begin testing with GRR.

> `sudo docker run --name grr-server -e EXTERNAL_HOSTNAME=localhost -e ADMIN_PASSWORD=demo -p 0.0.0.0:8000:8000 -p 0.0.0.0:8080:8080 grrdocker/grr:latest`

4. Once the initialization has finished you will be able to access the GRR Server GUI from your Ubuntu Client by browsing to the ip of your GRR host server on port 8000. When you are prompted for login information use the username "admin" and the password "demo".

## GRR Client

# Testing
## Client Features
## Server Features