Some common commands and fixes used throughout the app.

#### Inspecting Celery queues
`celery inspect scheduled --app=app.tasks`

http://celery.readthedocs.org/en/latest/userguide/monitoring.html#management-command-line-utilities-inspect-control

#### WEBrick long request fix
Sometimes when running ScoutRealtime behind a firewall, the requests might take ~5s each. This causes some delays in the realtime monitoring. 

```
vim /home/alf/.rvm/rubies/ruby-1.9.3-p545/lib/ruby/1.9.1/webrick/config.rb
```
Update `:DoNotReverseLookup => nil,` to `:DoNotReverseLookup => true,`

```
scout_realtime stop
scout_realtime start
```

http://stackoverflow.com/questions/1156759/webrick-is-very-slow-to-respond-how-to-speed-it-up