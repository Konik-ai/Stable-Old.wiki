### Method 1 - flash.konik.ai
Pairing any device (clean slate):
1. Flash your device using: https://flash.konik.ai/ in order to use our server.
![image](https://github.com/user-attachments/assets/76073a36-496b-4d7f-a908-91e6e0e828b7)

2. Scan QR code on the device
<img width="333" alt="image" src="https://github.com/user-attachments/assets/e444c506-6735-4cab-ba68-0a3f5fee7ba6"/>



### Method 2 - SSH
Pairing any device and re-uploading existing logs the stable.konik.ai
1. [SSH](https://github.com/commaai/openpilot/wiki/SSH) to the device. 

2. Paste this into `launch_openpilot.sh`:
```
export API_HOST=https://api.konik.ai/
export ATHENA_HOST=wss://athena.konik.ai

exec ./launch_chffrplus.sh
```
3. Remove previous pairing:
```
rm /data/params/d/DongleId 
sudo reboot
``` 

4. Go to https://stable.konik.ai/ (not connect.comma.ai) and pair using QR code from the device.

If files were already uploaded to connect.comma.ai, you can still reupload them to stable.konik.ai, by clearing the `user.upload` attribute, e.g. for last 30 days:
```
find /data/media/0/realdata -type f -mtime +30 -exec sh -c 'setfattr -x user.upload "$1" && echo "Removed user.upload from $1"' sh {} \;
```