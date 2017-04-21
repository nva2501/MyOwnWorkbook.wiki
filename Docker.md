docker run -it <image name> /bin/bash

docker ps -a   : All past running container details as well.

docker images

docker commit <container id> <ImageName you want> -- This will create  new image from the changes has been made on top of container. 

docker save -o /tmp/abc.tar  <ImageName you gave> -- You can move this tar to diffrent host and then if needed you can do wget.

docker load -i /tmp/abc.tar  