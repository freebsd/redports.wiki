## Summary
* Simple code, simple maintenance
* Reuse existing projects whenever possible

## Poller (GitHub)
* GitHub API implementation for commits and pull requests
* Creates GitHub comment or message when build is finished
* REST API written in PHP (Slim Framework)
* Writes the jobs into a SQLite database

## Master
* Redports API: Login/Logout, Jobs, Backends, Buildlog upload
* SSL only
* REST API written in PHP (Slim Framework)
* Data is transferred in JSON format
* Operates on the SQLite database

## Backend
* Backend always connects to the Master
* Fully automate configuration and maintenance
* Poudriere for building ports
* Process written in C using curl and threads (static compiled binary)
