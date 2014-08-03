### Ideas
- Statistics page showing off details of servers created, users online, etc... using D3 or some other cool library.
- URL Shortener service (guildbit.com/fD34j)
- Dockerfile to build murmur hosts, completely packaged with all necessary config and packages.
- First translated language to be French? According to linked source below it is the 2nd highest country for Mumble usage
- Sending automated messages to mumble chat when time is expiring. Possible 'ping' noise?
- Possible to stream output audio to web browser so user doesn't have to log into mumble?
- FAQs/Troubleshooting section for common issues. (Cert issues, passwords)
- Add Steam OpenID provider (http://flask.pocoo.org/snippets/42/)
- Shorter uuid URLs (https://github.com/stochastic-technologies/shortuuid)
- Rate limiting (http://flask-limiter.readthedocs.org/en/latest/)

##### Done
- ~~Simple blog for adding short updates and changelogs. Nothing fancy, just static html~~
- ~~Research Bandwidth/System monitor dashboards with some kind of API.~~
- ~~Add some type of realtime monitoring and logging platform. See link below.~~
- ~~Quality rating on server page. Since it's hard to test quality of the codec, bandwidth and latency, we should add some type of rating system on the server page to get feedback on quality.~~

### Concerns
- ~~Port range might need to be remapped to allow a wider range of virtual servers. Thinking 49152 through 65535 according to [source](http://stackoverflow.com/questions/218839/assigning-tcp-ip-ports-for-in-house-application-use)~~
- ~~This bug https://github.com/alfg/guildbit/issues/3~~

### Links to interesting stuff
- http://beepboopbeepbeep.blogspot.com/2012/06/getting-started-with-mumble-ruby.html
- http://stats.mumble.info/

### Monitoring stuff
- https://github.com/scoutapp/scout_realtime
- http://logio.org/