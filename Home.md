
# Requirements

Setup your database for persistence

```shell
sudo -u postgres createdb qbounty-backend
sudo -u postgres createuser qbounty
```


Set password and give privileges
```sql
alter role qbounty with encrypted password 'qbounty';
grant all privileges on database "qbounty-backend" to qbounty;
```