There are two components of the restarting procedure. One is the recovering QC scores and the other one is restarting the web application.

### Recovering QC scores

* PowerShell Terminal 1

```bash
ssh ab123@eristwo.partners.org
cd /data/predict/data_from_nda/
ls -lah .scores.pkl*
```

If `.scores.pkl` size is less than  100 Bytes, we can reasonably conclude that the scores were lost in the current crash. So we need to find out the last richest `.scores.pkl.gz.*`. Let's say it is `.scores.pkl.gz.20221212`. Now let's recover the scores:

```bash
rm .scores.pkl
cp .scores.pkl.gz.20221212 .scores.pkl.gz
gunzip .scores.pkl.gz
ls -lah .scores.pkl
```

You should see the recovered `.scores.pkl` has size greater than a few KBs. Now we are ready to restart the web app.

---

### Restarting web app

PowerShell Terminal 2:

```bash
ssh service@rc-predict-gen.partners.org
screen -r eegqc
# Ctrl-C to terminal the crashed instance
# Up arrow to retrieve the last uwsgi… command & run it
```

* Visit [https://predict-general.bwh.harvard.edu/eegqc/](https://predict-general.bwh.harvard.edu/eegqc/)

* Wait about one minute. The website inexplicably does not load on the first attempt. Stop the loading (click `X` on right/left of the address bar) and then force refresh (`Ctrl-F5`).

* If it still does not load, stop loading and force refresh again until the webpage appears.

* After the webpage appears, enter the master password and click `Filter` to make sure the web app is running properly. Keep an eye on terminal 2. Many logs will be populated in it.

* Once the web app is found stable, press `Ctrl-A` `Ctrl-D` sequentially to detach the live `screen`.
