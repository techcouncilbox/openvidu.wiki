### Build and Compile jar
Execute `mvn -DskipTests=true compile && mvn -DskipTests=true install` in openvidu-server directory

### Create image docker
Run create_image.sh file in openvidu-server/docker/openvidu-server-kms: `sh create_image.sh <version>`

### Tag image
`docker tag <docker_image_id> councilbox/server-kms:<version>`

### Run this image locally `*1`
Run councilbox_server_kms_docker.sh file in openvidu-server/src/main/resources

### Push image to docker hub
docker push councilbox/server-kms 

### Run Docker image command (If locally use [Sh file run *1](https://github.com/techcouncilbox/openvidu/wiki/Docker#run-this-image-locally-1))
`docker run -d -p 8443:8443 --name server-kms -v /var/run/docker.sock:/var/run/docker.sock -v /home/recordings:/home/recordings -e openvidu.recording=false -e openvidu.recording.path=/home/recordings -e openvidu.recording.free-access=false -e openvidu.secret=YOUR_SECRET -e openvidu.publicurl=https://217.182.136.130:8443/ --net="host" councilbox/server-kms:<version>`