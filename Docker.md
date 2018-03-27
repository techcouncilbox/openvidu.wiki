### Build and Compile jar
Execute `mvn -DskipTests=true compile && mvn -DskipTests=true install` in openvidu directory

### Create image docker
Run create_image.sh file in openvidu-server/docker/openvidu-server-kms: `sh create_image.sh <version>`

### Tag image
`docker tag <docker_image_id> councilbox/server-kms:<version>`

### Push image to docker hub
docker push councilbox/server-kms 