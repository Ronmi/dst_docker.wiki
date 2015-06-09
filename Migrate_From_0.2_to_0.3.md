* run `dst.sh remove folder` to every server to stop and remove the docker container.
* run `docker rmi dstserver` to remove docker image
* run `build-dstserver.sh` to rebuild the image
* put `dedicated_server_mods_setup.lua` together with `settings.ini`
* run `dst.sh update` to recreate containers
* start server and enjoy it!