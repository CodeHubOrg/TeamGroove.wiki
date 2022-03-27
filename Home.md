Welcome to the TeamGroove wiki!

# Where is everything?

* [Anna's original vision](https://docs.google.com/document/d/1zQP2r0qbbrsY_xyxUla5yw2GloSZ7lhKQjWbwl0h3u0/edit#)
* [Our Slack channel #python_workshop on CodeHub](https://codehubbs.slack.com/archives/CKS8KR24X)
* [TeamLocker](https://github.com/CodeHubOrg/TeamLocker) a spin-off project of TeamGroove
* [Imagining the Console Client](Imagining-the-Console-Client)
* OBSOLETE: [Our Scrum Board on Zenhub](https://app.zenhub.com/workspaces/teamgroove-workspace-6022fccc14285f00118e8928/board)
* OBSOLETE: [Our project board on Miro](https://miro.com/app/board/o9J_lWgJ4b8=/)

# Design Decisions

* Relational database as data store
* Web and command-line user interfaces
* [The 12 Factor](https://12factor.net/) principles:
1. **Codebase:** - One codebase tracked in revision control, many deploys
1. **Dependencies:** - Explicitly declare and isolate dependencies
1. **[Config](https://12factor.net/config):** Store config in the environment - we're using the [python-dotenv module](https://github.com/theskumar/python-dotenv)
1. **Backing services:** - Treat backing services as attached resources
1. **Build, release, run:** - Strictly separate build and run stages
1. **Processes:** - Execute the app as one or more stateless processes
1. **Port binding:** - Export services via port binding
1. **Concurrency:** - Scale out via the process model
1. **Disposability:** - Maximize robustness with fast startup and graceful shutdown
1. **Dev/prod parity:** - Keep development, staging, and production as similar as possible
1. **Logs:** - Treat logs as event streams
1. **Admin processes:** - Run admin/management tasks as one-off processes1

# Tech Decisions

* [Python3](https://www.python.org/) as our programming language. At least version 3.6.
* [Black](https://black.readthedocs.io/en/stable/) as our code formatter.
* [PyCharm](https://www.jetbrains.com/pycharm/) and [Visual Studio Code](https://code.visualstudio.com/) as the preferred IDEs
* [Spotipy](https://www.youtube.com/watch?v=7J_qcttfnJA) as the API.
  * [Scopes in Spotify](https://developer.spotify.com/documentation/general/guides/scopes/)
* [Django](https://www.djangoproject.com/) as the web framework.
* [SQLite](https://sqlite.org/index.html) as our initial backend
* [poetry](https://python-poetry.org/) as our package and virtual environment manager
* [Bootstrap4](https://getbootstrap.com/docs/4.0/getting-started/introduction/) as our front-end Web framework

# Handy links

* [Automate Spotify with Python](https://www.youtube.com/watch?v=7J_qcttfnJA)
* [Modern Test-Driven Development in Python](https://testdriven.io/blog/modern-tdd/)
* [YouTube: Getting Started with Django](https://youtu.be/UmljXZIypDc) recommended by Adam Ward and uses Bootstrap too.
