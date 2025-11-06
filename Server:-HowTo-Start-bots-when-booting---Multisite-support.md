As a server owner you very probably want to integrate FGCom-mumble server components in a way that the services will start when the server starts.

As all components have parameters for hostnames etc, this is supported.

## Make bots start at boot time
While the proper technique would be to write systemd unit files, I did not had the time to do this yet.
But a simple set of shell scripts will do the trick too.

Add a file `runbots.sh` which will check if a bot needs starting and if so, calls it.  
The script has the following content:
```bash
#!/bin/bash

instance="dev"
host="localhost"

if [[ not -z "$instance" ]]; then 
  cd "fgcom-mumble-$instance/server/"
else
  cd "fgcom-mumble/server/"
  inst="1"
fi

# start bots
if [[ -z "$(pgrep -f fgcom-botmanager.sh.+sdb=/home/beni/fgcom-web.$instance.db)" ]]; then
        bash fgcom-botmanager.sh --host=$host --channel=fgcom-mumble --slog=statusbot.log --sweb=http://fgcom.hallinger.org/fgcom.$instance/ --sdb=/home/beni/fgcom-web.$instance.db --sstats=/home/beni/fgcom-usage.$instance.stats --plog=playback.log --fnotify=/tmp/fgcom-fnotify-fifo.$instance --rlog=recbot.log --debug 2>&1 > botmanager.log &

fi

# Radio satellite
if [[ -z "$(pgrep -f fgcom-radio-playback.bot.lua.+$host=$host)" ]]; then
        sleep 5

        luajit fgcom-radio-playback.bot.lua --host=$host --sample=recordings/casualties_of_war.ogg --frq=0.345 --lat=45.0 --lon=-30.0 --hgt=10000000 --callsign=wesnothSAT --ttl=0 --pwr=10000 2>&1 > bot-radio-sattelite.log &
fi


cd - >/dev/null
```

And then add to the user crontab (`~$ crontab -e`):
```crontab
# run FGCom-mumble server bots
@reboot /home/beni/runbots.sh
```

Alternatively to crontab, you also might install a proper systemd unit file...


## How to do a multi instance setup
Sometimes it could be beneficial to run a set of bots for multiple different mumble servers (like a dev and production environment).
This also is easily supported by adapting structures a bit.

### Checkout the project at different places
The basis is a git checkout (or release deployment) in a separate folder for each instance, so you can have a set of different versions.  
Choose a naming convention like this: "`fgcom-mumble-<instance_name>`", like `fgcom-mumble-dev`.

### Adapt bot start script
As you might noticed, the above start scripts have parameters.
- Copy the script for each instance and name it accordingly.
- Adapt the parameters at the script start.
- add the start script to your crontab like described above.

### Adjust your webserver
In case you are running a webserver to serve the fgcom-mumble server status page, you also want to adapt your webserver.
The normal way to do this is to setup vhosts, so your webserver can differentiate between hosts by the domain name used; each domain then serves the instances `statuspage/` folder as webroot.

If this is not possible, you can also setup a multisite served by one webroot on a single domain:
- Instruct your webserver to:
  - serve a common folder (like `/var/www/`)
  - to follow links
  - autogenerate an index (so you see links to subfolders).
- In that folder, add short links to the fgcom statuspage directorys, like `/var/www$ ln -s /home/fgcom/fgcom-mumble-dev/server/statuspage/ fgcom.dev`.
- Adjust each statuspage `config.ini` so it picks up the correct status and db data files.
- If you want to go fancy, you can also add a nice looking selection page:
  - expose the `inc` dir on this level: `/var/www$ ln -s fgcom.dev/inc/`
  - add an index.html site, containing code like this (and adapt the table to your needs):
```html
<!DOCTYPE html>
<html>
<head>
        <meta charset="utf-8">
        <title>FGCom-mumble Live status page</title>
        <meta name="author" content="Benedikt Hallinger">
        <meta name="description" content="FGCom-mumble online status">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta http-equiv="expires" content="5">
        <link rel="shortcut icon" type="image/png" href="inc/fgcom_logo.png"/>
        <link rel="stylesheet" href="inc/style.css">
        <style>
                th {
                        width:15em;
                }
        </style>
</head>
<body>

<div class="header">
            <div class="title">
                <h1>FGCom-mumble: live status page</h1>
                <span class="userinfo"> </span>
                <span class="lastdbupdate "> </span>
                <div id="donate_box">
                        <div id="donate_box"><div><a id="donate_paypalme" alt="Donate: PaypalMe/BeniH" target="_blank" href="https://www.paypal.com/paypalme/BeniH/5"><img src="https://img.shields.io/badge/Help_keep_this_running-PaypalMe/BeniH-blue?logo=paypal"></a></div>
                </div>
           </div>
</div>

<div class="body">
  <div class="flex">
    <div class="section s_users">
        <h2>Please select your service</h2>
        <table>
                <tr> <th>Production</th>   <td><a href="/fgcom.prod1/">radio-mumble.flightgear.fr</a></td> </tr>
                <tr> <th>Development</th>  <td><a href="/fgcom.dev/">fgcom.hallinger.org</a></td> </tr>
        </table>
    </div>
  </div>
</div>


<div class="footer">
  <a href="https://github.com/hbeni/fgcom-mumble"><img height="15px" width="37px" src="inc/GitHub_Logo.png" />hbeni/fgcom-mumble</a> | <a href="https://www.gnu.org/licenses/gpl-3.0.html"><img height="15px" width="44px" src="inc/gplv3-88x31.png" alt="GPLv3"/></a> | &copy; 2025 Benedikt Hallinger
</div>

</body>
</html>
```