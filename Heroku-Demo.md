Upgrade and reinstall the app:

1. Set maintenance mode (via web)
1. Opt-in to latest stack (via web)
1. `heroku auth:login`
1. https://help.heroku.com/18PI5RSY/how-do-i-clear-the-build-cache
1. `NETDISCO_HOME=/..../netdisco scripts/update.sh`
1. `git push`

Restore the database:

1. Reset Database (via web)
1. `heroku auth:login`
1. `heroku run bash`
1. `netdisco-deploy`
#1. `netdisco-do psql -e 'delete from users, statistics, dbix_class_schema_versions'`
1. `pg_restore -a netdisco2-demo-cumulus.db.bin`
