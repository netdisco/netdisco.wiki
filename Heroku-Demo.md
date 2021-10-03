IGNORE THIS OLD DOCUMENTATION!!!

Heroku is now all automatically maintained by GitHub Actions


Upgrade and reinstall the app:

1. Set maintenance mode (via web)
1. Opt-in to latest stack (via web) !!! do not upgrade to Heroku-20 (NetAddr::IP fails to install)
1. `heroku auth:login`
1. https://help.heroku.com/18PI5RSY/how-do-i-clear-the-build-cache
1. `NETDISCO_HOME=/Users/oliver/git/netdisco scripts/update.sh`

Restore the database:

1. **Reset Database** (via web)
1. `heroku auth:login`
1. `cpanm DBD::Pg` (get SSL compiled into DBD::Pg)
1. `cd ../netdisco`
1. `DANCER_ENVDIR=/Users/oliver/git/netdisco2-demo/environments bin/netdisco-deploy`
1. `NETDISCO_HOME=/Users/oliver/git/netdisco2-demo perl -Ilib bin/netdisco-do psql`
1. DELETE FROM users;
1. DELETE FROM statistics;
1. DELETE FROM sessions;
1. DELETE FROM dbix_class_schema_versions;
1. ALTER TABLE device RENAME COLUMN num_ports TO ports;
1. `cd ../netdisco2-demo`
1. `head -10 environments/deployment.yml`
1. `pg_restore -a -x -O -1 -h XXX -U XXX -d XXX -W netdisco2-demo-cumulus.db.bin`
1. `cd ../netdisco`
1. `DANCER_ENVDIR=/Users/oliver/git/netdisco2-demo/environments bin/netdisco-deploy`
1. `cd ../netdisco2-demo`
1. `git commit --allow-empty -m 'Trigger Heroku'`
1. `git push`

Then:

1. Unset maintenance mode (via web)
1. `heroku logs --tail`