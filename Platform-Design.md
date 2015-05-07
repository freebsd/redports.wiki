## Summary
* Simple code, simple maintenance
* Reuse existing projects whenever possible
* .redports.json in user repository defines user settings

## Master (manages the job queue)
* Redports API: Login/Logout, Jobs, Backends, Buildlog upload
* GitHub API implementation for commits and pull requests
* Writes the jobs into a Redis database
* Creates GitHub comment or message when build is finished
* REST API written in PHP (Slim Framework)
* Data is transferred in JSON format
* Operates on the Redis database
* resque for async tasks (mail, github answers, ...)

## Node (backend client)
* Client written in php
* Connects to the Master via HTTPS (curl)
* Poudriere for building ports
