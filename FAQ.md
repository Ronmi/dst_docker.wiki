## Can I serve two (or more) different worlds at the same time?
Yes you certainly can! Just create sub-folders in `servers` folder, put essential files (like `settings.ini`) in it, and do the create/start job with `dst.sh`.

## Can I provide different mods to different world?
Sure!
But there's only one copy of `dedicated_server_mods_setup.lua`.
So you have to control what you want in `modoverrides.lua`, which should be put at the same place of `settings.ini`

## How to add new mods in current world?
After ver 0.3, it's possible to install mod without rebuild base image.

Just put the `dedicated_server_mods_setup.lua` file together with `settings.ini` and restart your server, everything is done!

For user using older version, see [[Migrate_From_0.2_to_0.3]]