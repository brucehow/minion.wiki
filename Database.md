All UWALC related information is stored under the `uwaulc` database. Currently there are no other databases, but there is a large room for scalability for other servers/clubs.

The database tables are as shown below. As the field names are intuitive, I will only briefly outline each fields.

| users | |
| ----- | --- |
student_id | Primary Key
name | Full name
discord | Discord discriminator (e.g. Bruce#1234)
discord_id | Discord ID (e.g. 1234567890123456789)
summoner | IGN (e.g. Bruce)
summoner_id | Summoner ID (e.g. dhgRDWjwi132131)
join_ts | Join timestamp
end_ts | Membership expiry timestamp

| points | |
| --- | --- |
student_id | Foreign Key
points | Rift Champions Points
wins | Wins for W/L calculation
losses | Losses for W/L calculation
mvp | MVP count
ace | Ace count

| profiles | |
| --- | --- |
student_id | Foreign Key
position | Club position Enum
badges | Profile Badges Comma Separated Enum

| tftpoints | `depreciated` |
| --- | --- |