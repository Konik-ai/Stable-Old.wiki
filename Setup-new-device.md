## Method 1 - pairing any device (clean slate):
Just flash your device using: https://flash.konik.ai/ in order to use our server.


## Method 2 - pairing any device and re-uploading existing logs the stable.konik.ai:
Paste this into `launch_openpilot.sh`:
```
export API_HOST=https://api.konik.ai/
export ATHENA_HOST=wss://athena.konik.ai

exec ./launch_chffrplus.sh
```

Remove previous pairing:
```
rm /data/params/d/DongleId 
sudo reboot
``` 

If files were already uploaded to connect.comma.ai, you can still reupload them to stable.konik.ai, by clearing the `user.upload` attribute, e.g. for last 30 days:
```
find /data/media/0/realdata -type f -mtime +30 -exec sh -c 'setfattr -x user.upload "$1" && echo "Removed user.upload from $1"' sh {} \;
```
