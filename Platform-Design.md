## Summary
* Simple code, simple maintenance
* Backends register at the master server (pull only)
* focus on GitHub whenever possible

## Master
* Slim Framework (PHP) with REST API
* Redports API: Jobs, Backends, Login/Logout, Buildlog upload
* GitHub API integration (triggered per commit)
* GitHub PULL Request support (optional)
* Creates GitHub comment or message when build is finished
* SSL only

## Backend
* Backend always connects to the Master
* Data is transferred in JSON format
* Fully automate Backend configuration and maintenance
* Poudriere for building ports
* Process written in C using curl and threads (static compiled binary)
