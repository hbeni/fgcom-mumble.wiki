For example: `wesnothSAT.dev.service`;
drop the file into `/lib/systemd/system/wesnothSAT.dev.service`, then adjust the host and install dir.
You might surely also alter the name and the sample.

```
[Unit]
Description=FGCom wesnoth radio satellite
Wants=network-online.target
After=network-online.target

[Service]
Environment="FGCOM_HOST=your-mumble.host"
Environment="FGCOM_DIR=/home/youruser/fgcom-mumble/server/"
User=youruser
Group=youruser
Type=simple
StandardOutput=null
StandardError=null
ExecStart=/bin/bash -c 'cd "${FGCOM_DIR}" && exec stdbuf -oL -eL /usr/bin/luajit fgcom-radio-playback.bot.lua \
  --host="${FGCOM_HOST}" \
  --sample=recordings/casualties_of_war.ogg \
  --frq=0.345 --lat=45.0 --lon=-30.0 --hgt=10000000 \
  --name=FGCOM-RADIO-Wesnoth-%%s \
  --callsign=wesnothSAT \
  --ttl=0 --pwr=10000 --speed=135,15500,0 \
  >"bot-radio-sattelite.log" 2>&1'
KillSignal=SIGINT
KillMode=process
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target

```