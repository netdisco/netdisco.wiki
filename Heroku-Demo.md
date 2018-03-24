* set `require_role false_admin` on:
  * AdminTask.pm => delete
  * AdminTask/Users.pm => add/del/update
* monkeypatch `munge_hispeed()` from SNMP::Info into Device/Neighbors.pm

disable check userlog