## Basic Description
Cron is the service that will auto-run scripts based off a timer.

## Key Directories:
```bash
# System:
/etc/cron*
/etc/cron.d/
/etc/cron.hourly/
/etc/cron.monthly/
/etc/cron.daily/
/etc/anacron/
/etc/crontab

# User:
/var/spool/cron/<user>/ #For Redhat based systems
/var/spool/cron/crontabs/<user>/ # for Debian based systems

sudo crontab -u username -l # all crons for a user

# need to check the /etc files for system crons
```

