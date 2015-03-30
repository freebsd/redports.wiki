## Summary
* Simple code, simple maintenance
* Reuse existing projects whenever possible
* .redports.json in user repository defines user settings

## Poller (GitHub API integration)
* GitHub API implementation for commits and pull requests
* Creates GitHub comment or message when build is finished (async)
* REST API written in PHP (Slim Framework)
* Writes the jobs into a SQLite database

## Dispatcher (manages the job queue)
* Redports API: Login/Logout, Jobs, Backends, Buildlog upload
* SSL only
* REST API written in PHP (Slim Framework)
* Data is transferred in JSON format
* Operates on the SQLite database
* Small Async Dispatcher in SQLite database (mail, github answers, ...)

## Backend Master (poudriere master)
* Connects to the Master via HTTPS
* Client written in C using curl and threads (static compiled binary)
* Poudriere for building ports

## Backend Node (poudriere node)
* Distributed Node of Poudriere
* Fully automate configuration and maintenance
* Possibility to bring it up on a cloud provider