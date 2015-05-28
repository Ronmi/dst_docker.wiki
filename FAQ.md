## Can I serve two (or more) different worlds at the same time?
Yes you certainly can! Just create sub-folders in `servers` folder, put essential files (like `settings.ini`) in it, and do the create/start job with `dst.sh`.

## Can I provide different mods to different world?
Sure!
But there's only one copy of `dedicated_server_mods_setup.lua`.
So you have to control what you want in `modoverrides.lua`, which should be put at the same place of `settings.ini`

## How to add new mods in current world?
I'm still working on easier process to add mods.
Right now, you must recreate your base system image to add new mods:
- edit `dst/dedicated_server_mods_setup.lua`
- use `dst.sh remove folder_name` to remove every docker container you created.
- run `docker rmi dstserver` to remove system image
- run `build-dstserver.sh` to recreate system image
- use `dst.sh` to create and start game servers