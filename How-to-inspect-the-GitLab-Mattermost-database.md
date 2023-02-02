# How to inspect the GitLab Mattermost database

Log into your GitLab server, become root and then the user gitlab-psql.

```
su -s /bin/bash - gitlab-psql
```

Start the PostgreSQL command-line client, connect to the database and list the tables.

```
gitlab-psql
\l
\c mattermost_production
\d
\d Channels
\d Teams
\d Posts
\d FileInfo
```

List the channels.

```sql
SELECT t.DisplayName AS Team, c.DisplayName AS Channel, c.Id AS ChannelId, COUNT(p.Id) AS Posts
FROM Channels AS c
LEFT JOIN Posts AS p ON c.Id = p.ChannelId
LEFT JOIN Teams AS t ON c.TeamId = t.Id
GROUP BY t.DisplayName, c.DisplayName, c.Id
ORDER BY t.DisplayName, c.DisplayName;
```