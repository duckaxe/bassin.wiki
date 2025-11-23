### Any requirements?

Bitcoin Node fully synced and running.


### Which Stratum credentials should be used?

Point your miner to:
  * Host: `umbrel` or `umbrel.local` or `umbrelIP` _(depends on your network settings)_
  * Port: `3456`
  * User: `user.worker`
  * Password: `x`

Use a standard 42-character BTC address for user.

### Does Bassin have an umbrelOS widget?

Of course. Activate the widget on your umbrelOS dashboard.


### How can I check the Mempool to see if Bassin has found a block?

Bassin has his own signature `/mined by Bassin/`, which will appear inside the found block.


### Is there a notification when a block is found?

The ckPool installed in Bassin does not provide any information on whether a block has been found. Nor does it provide any details on the difficulty of the Bitcoin network. This means that Bassin is unable to determine whether a block has been found. For data protection reasons, the use of external services such as the Mempool API should be avoided.


### Are there any sweets for nerds?

Bassin offers a dashboard for terminal enthusiasts:
* Login to your Umbrel
* `cd ~/umbrel/app-data/bassin/data`
* `mkdir tools`
* `cd tools`
* `wget https://gist.githubusercontent.com/duckaxe/c550a8df989d9b4e3e22fa32bb7c7d15/raw/27c73a45ef55936ff56f215e9bf8b92b2824846c/dashboard.cjs`
* `node dashboard.cjs`


### What settings are set for ckPool?

Bassin uses ckPool's default settings (see [CONFIGURATION](https://bitbucket.org/ckolivas/ckpool-solo/src/solobtc/)). Only the `btcsig` and `logdir` values have been adjusted for Bassin. The configuration can be edited at any time. The path to the configuration template is as follows: `/data/config/ckpool.conf.template`. Stop the Bassin app before changing the file. 

The suggested difficulty can be set directly in your miner's pool settings.


### Is there a system log?

ckPool provides a log file `/data/www/ckpool.log` with some pool data, events and system health.
```
tail -100f ~/umbrel/app-data/bassin/data/www/ckpool.log
```


### Data seems to be incorrect

The installed ckPool instance performs all measurements and calculations received from your miner. Bassin consumes data from the ckPool over API and displays all numbers without manipulation.


### Hashrate Chart disappears

Although Bassin does not provide a database, live data for the hashrate chart is not stored permanently. Rather, it is only collected and displayed when the browser tab is active. To save memory, the browser stops collecting data as soon as the tab becomes inactive.


### What about the community version?

The Umbrel community version is no longer under development. Please get the app from the [Umbrel App Store](https://apps.umbrel.com/app/bassin).


### Are donations welcome?

* `bc1q8w3sx9zlyytlhrj37h7xhgdzemnw0zj5maway4`
* [+wonderfulspring37](https://paynym.rs/+wonderfulspring37)


### What does Bassin mean?

> A "bassin de nage" is a purpose-built swimming pool for lap swimming.


### Anything else?
* Bassin Dashboard updates every 60 seconds. You can see the thin progress bar above the footer.