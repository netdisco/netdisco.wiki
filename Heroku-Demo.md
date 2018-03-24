* set `require_role false_admin` on:
  * AdminTask.pm => delete
  * AdminTask/Users.pm => add/del/update
* monkeypatch `munge_hispeed()` from SNMP::Info into Device/Neighbors.pm

disable check userlog

1. Reset Database on Heroku
1. netdisco-deploy
1. delete from users, statistics, dbix_class_schema_versions
1. pg_restore -a