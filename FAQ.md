> Applicable for Bassin v2


### Any requirements?

Bitcoin Node fully synced and running.


### Which Stratum credentials should be used?

Point your miner to:
  * Host: `umbrel` or `umbrel.local` or `umbrelIP` _(depends on your network settings)_
  * Port: `3456`
  * User: `btcaddress.worker`
  * Password: `x`


### Does Bassin have an umbrelOS widget?

Of course. Activate the widget on your umbrelOS dashboard.


### Is it possible to hide the username?

Click the username to toggle its visibility. The setting won't be saved.


### Are there any sweets for nerds?

Bassin Dashboard offers a version for terminal enthusiasts:
* Login to your umbrelOS
* `cd ~/umbrel/app-data/bassin/data`
* `mkdir tools`
* `cd tools`
* `wget https://gist.githubusercontent.com/duckaxe/c550a8df989d9b4e3e22fa32bb7c7d15/raw/27c73a45ef55936ff56f215e9bf8b92b2824846c/dashboard.cjs`
* `node dashboard.cjs`


### What settings are set for CKPOOL?

Bassin uses CKPOOL's default settings (see [CONFIGURATION](https://bitbucket.org/ckolivas/ckpool-solo/src/solobtc/)). Only the `btcsig` and `logdir` values have been adjusted for Bassin. The configuration can be edited at any time. The path to the configuration template is as follows: `/data/config/ckpool.conf.template`. Stop the Bassin app before changing the file. 

The suggested difficulty can be set directly in your miner's pool settings.


### Data seems to be incorrect

The installed CKPOOL instance performs all measurements and calculations received from your miner. Bassin consumes data from the CKPOOL over API and displays all numbers without manipulation.


### Hashrate Chart disappears

Although Bassin does not provide a database, live data for the hashrate chart is not stored permanently. Rather, it is only collected and displayed when the browser tab is active. To save memory, the browser stops collecting data as soon as the tab becomes inactive.


### What about the community version?

The community version is no longer under development. Please get the app from the [Umbrel App Store](https://apps.umbrel.com/app/bassin).


### Are donations welcome?

Donations sent to `bc1qvs74ay5q06f60cmthctvzg5kpsjz74qcuf99ln` are welcome and will be used to purchase additional hardware for testing. [Umbrel Home](https://umbrel.com/umbrel-home) and [Start9 Server](https://store.start9.com/). For transparency reasons, no LN/PayNym address is provided here.


### What does Bassin mean?

> A "bassin de nage" is a purpose-built swimming pool for lap swimming.


### Anything else?
* Bassin Dashboard updates every 60 seconds. You can see the progress bar above the footer.
* CKPOOL provides a log file `/data/www/ckpool.log` with pool data, events and system health.