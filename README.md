# metasource

```
                                .
                              .o8
ooo. .oo.  .oo.    .ooooo.  .o888oo  .oooo.    .oooo.o  .ooooo.  oooo  oooo  oooo d8b  .ooooo.   .ooooo.
`888P"Y88bP"Y88b  d88' `88b   888   `P  )88b  d88(  "8 d88' `88b `888  `888  `888""8P d88' `"Y8 d88' `88b
 888   888   888  888ooo888   888    .oP"888  `"Y88b.  888   888  888   888   888     888       888ooo888
 888   888   888  888    .o   888 . d8(  888  o.  )88b 888   888  888   888   888     888   .o8 888    .o
o888o o888o o888o `Y8bod8P'   "888" `Y888""8o 8""888P' `Y8bod8P'  `V88V"V8P' d888b    `Y8bod8P' `Y8bod8P'

Performant source for RPM repositories metadata                                              MDAPI v4.x.x
```

MetaSource is a performant source for RPM repositories metadata which has an
access to the metadata of the different Fedora Linux package repositories and
will serve you the most recent information available. It will parse through
the "updates-testing" repository before moving onto the likes of "updates" and
"releases" repository if no information is found in the previous repository.

Utilize the fast lookup interface to acquaint yourself with the API endpoints
and expected outputs. Press `ENTER` after typing the name to execute a lookup
in a new window. If you query for a non-existent branch - it will return an
**HTTP 400** error. If you query for a non-existent package - it will return
an **HTTP 404** error. Please report persistent **HTTP 500** errors to the
[Fedora Infrastructure](https://pagure.io/fedora-infrastructure/issues) team.

## Deployment

https://metasource.gridhead.net/

## Development

### Codebase structure

MetaSource has two subcommands: the `database` subcommand fetches repository
metadata and builds SQLite databases; `dispense` serves queries against those
databases. Both share the database directory configured by `-location`.

#### Entry points and configuration

| File | Responsibility |
| --- | --- |
| [main.go](main.go) | Parses command-line flags and dispatches to the selected subcommand. |
| [option/database.go](metasource/option/database.go) | Calls the metadata download and database generation driver. |
| [option/dispense.go](metasource/option/dispense.go) | Registers HTTP routes and middleware and starts the HTTP server. |
| [config/base.go](metasource/config/base.go) | Defines repository URLs, database paths, SQL statements, server defaults and logging configuration. |

#### Metadata ingestion

The driver discovers repositories, reads their metadata manifests, downloads
and extracts XML, verifies checksums, and hands the XML to the reader package.
The reader generates primary, filelists and other SQLite databases. The driver
moves the generated databases into the configured database directory.

| File | Responsibility |
| --- | --- |
| [driver/main.go](metasource/driver/main.go) | Coordinates repository discovery, obsolete branch cleanup and processing. |
| [driver/rsrc.go](metasource/driver/rsrc.go) | Retrieves release branches from Bodhi. |
| [driver/popu.go](metasource/driver/popu.go) | Builds the list of source and binary repository metadata locations. |
| [driver/meta.go](metasource/driver/meta.go) | Reads `repomd.xml` to locate primary, filelists and other XML metadata and their checksums. |
| [driver/proc.go](metasource/driver/proc.go) | Coordinates each repository's download, extraction, verification, database generation and indexing. |
| [driver/pull.go](metasource/driver/pull.go) | Downloads metadata archives. |
| [driver/fish.go](metasource/driver/fish.go) | Extracts compressed metadata archives. |
| [driver/hash.go](metasource/driver/hash.go) | Verifies the SHA-256 checksums of extracted metadata. |
| [driver/cont.go](metasource/driver/cont.go) | Applies indexes to the generated primary database. |
| [driver/util.go](metasource/driver/util.go) | Manages temporary directories, transfers generated databases and removes obsolete branch databases. |
| [reader/plus.go](metasource/reader/plus.go) | Parses RPM metadata using createrepo_c and coordinates database writers. |
| [reader/prmy.go](metasource/reader/prmy.go) | Writes package details and dependencies to the primary database. |
| [reader/file.go](metasource/reader/file.go) | Writes file list metadata to the filelists database. |
| [reader/othr.go](metasource/reader/othr.go) | Writes changelog metadata to the other database. |

#### Queries and HTTP responses

The `routes` package handles HTTP requests and calls `lookup` to read the
local SQLite databases. For example, a request to `/{vers}/pkg/{name}`
starts in `routes/prmy.go`, uses `lookup/prmy.go` to find the package and
repository, then reads dependencies and co-packages to construct the JSON
response.

| File | Responsibility |
| --- | --- |
| [lookup/brch.go](metasource/lookup/brch.go) | Lists branches from local primary database filenames. |
| [lookup/prmy.go](metasource/lookup/prmy.go) | Looks up binary package details in the primary databases. |
| [lookup/srce.go](metasource/lookup/srce.go) | Looks up packages by source RPM. |
| [lookup/file.go](metasource/lookup/file.go) | Retrieves a package's file lists. |
| [lookup/othr.go](metasource/lookup/othr.go) | Retrieves a package's changelog entries. |
| [lookup/plus.go](metasource/lookup/plus.go) | Retrieves dependency information for a package. |
| [lookup/coop.go](metasource/lookup/coop.go) | Finds packages sharing the same source RPM. |
| [lookup/rela.go](metasource/lookup/rela.go) | Finds packages matching a dependency relation. |
| [routes/brch.go](metasource/routes/brch.go) | Handles the `/branches` endpoint. |
| [routes/prmy.go](metasource/routes/prmy.go) | Handles package metadata requests. |
| [routes/srce.go](metasource/routes/srce.go) | Handles package metadata requests by source RPM name. |
| [routes/file.go](metasource/routes/file.go) | Handles package file list requests. |
| [routes/othr.go](metasource/routes/othr.go) | Handles package changelog requests. |
| [routes/rela.go](metasource/routes/rela.go) | Handles package relationship requests. |
| [routes/home.go](metasource/routes/home.go) | Builds the homepage data, including available branches and database timestamps, and renders the HTML template. |
| [routes/stat.go](metasource/routes/stat.go) | Serves embedded CSS, JavaScript, fonts and images from [routes/assets/](metasource/routes/assets/). |
| [routes/shapes/home.html](metasource/routes/shapes/home.html) | Defines the homepage template. |

#### Shared data models and tests

| File | Responsibility |
| --- | --- |
| [models/dict.go](metasource/models/dict.go) | Defines the JSON package, dependency, file list and changelog response structures. |
| [models/home.go](metasource/models/home.go) | Defines internal repository, metadata file and database query structures. |
| [models/page.go](metasource/models/page.go) | Defines data passed to the homepage template. |
| [models/rels.go](metasource/models/rels.go) | Defines the Bodhi release API response structures. |
| [models/sxml.go](metasource/models/sxml.go) | Defines the XML structures for repository metadata manifests. |

The [test/](test/) directory follows the implementation file names, such as
[test/lookup_prmy_test.go](test/lookup_prmy_test.go) and
[test/routes_prmy_test.go](test/routes_prmy_test.go). Shared test helpers live
in [test/base.go](test/base.go), with sample XML and SQLite databases in
[test/assets/](test/assets/). Run `make test` in the development environment
to exercise the implementation and check coverage.

### Natively

1.  Ensure the most recent version of `go`, `createrepo_c-devel` and `git` installed.
    ```
    $ sudo dnf install go createrepo_c-devel git pre-commit --setopt=install_weak_deps=False
    ```
2.  Clone the repository contents to your local projects directory.
    ```
    $ git clone https://github.com/gridhead/metasource.git
    ```
3.  Make the cloned repository your present working directory.
    ```
    $ cd metasource
    ```
4.  Install the git hook scripts
    ```
    $ pre-commit install
    ```
5.  Build the executable binary using the following command.
    ```
    $ go build -o meta main.go
    ```
6.  View the help contents of the service's command line interface.
    ```
    $ ./meta --help
    ```
    ```
    Usage of ./side:
      -location string
            Set the database location (default "/var/tmp/metasource")
      -loglevel string
            Set the application loglevel (default "info")
    ```
    ```
    $ ./meta
    ```
    ```
    INF Expected either 'database' or 'dispense' subcommand
    ```
7.  Ensure that you have at least 10GiB of storage for RPM repositories metadata.
    ```
    $ df -h
    ```
8.  Download the databases to a temporary directory of your choice.
    ```
    $ ./meta -location /var/tmp/metadata database
    ```
9.  Schedule the database fetching task in a periodically running cronjob.
    ```
    $ cron
    ```
10.  Start the service backend after the database download has finished.
    ```
    $ ./meta -location /var/tmp/metadata dispense
    ```
11. Access the service endpoints using the `curl` command or an internet browser.
    ```
    $ curl -i http://localhost:8080/
    ```
    ```
    HTTP/1.1 200 OK
    Content-Type: text/html
    Vary: Origin
    Date: Tue, 08 Apr 2025 06:29:18 GMT
    Transfer-Encoding: chunked
    ...
    ```
12. Press `Ctrl+C` keyboard combination to shut down the service backend.
    ```
    2025/04/08 06:35:32 "GET http://192.168.0.100/ HTTP/1.1" from 192.168.0.210:48164 - 200 6775B in 115.115µs
    2025/04/08 06:35:35 "GET http://192.168.0.100/branches HTTP/1.1" from 192.168.0.210:48164 - 200 183B in 318.308µs
    2025/04/08 06:35:39 "GET http://192.168.0.100/rawhide/pkg/kernel-devel HTTP/1.1" from 192.168.0.210:48164 - 200 2392B in 3.45733ms
    2025/04/08 06:35:42 "GET http://192.168.0.100/rawhide/srcpkg/python-natsort HTTP/1.1" from 192.168.0.210:48164 - 404 15B in 34.494555ms
    2025/04/08 06:35:45 "GET http://192.168.0.100/rawhide/files/kernel-core HTTP/1.1" from 192.168.0.210:48164 - 200 1038B in 1.038465ms
    2025/04/08 06:35:47 "GET http://192.168.0.100/rawhide/changelog/systemd-networkd HTTP/1.1" from 192.168.0.210:48164 - 200 1924B in 877.515µs
    ^C
    ```
13. Consider contributing to the project with methods that you see feasible.

### Containerized

1.  Ensure the most recent version of [`podman`](https://podman.io/docs/installation) is installed.
    ```
    $ sudo dnf install podman --setopt=install_weak_deps=False
    ```
2.  Clone the repository contents to your local projects directory.
    ```
    $ git clone https://github.com/gridhead/metasource.git
    ```
3.  Make the cloned repository your present working directory.
    ```
    $ cd metasource
    ```
4.  Build the image.
    ```
    $ podman build --security-opt label=disable --tag t0xic0der/metasource:latest .
    ```
5.  Populate the database.
    ```
    $ podman run \
        --rm \
        --volume="metasource_db:/db" \
        --name="metasource" \
        --detach metasource:latest \
        -loglevel info \
        -location /db \
        database
    ```
6.  Execute the container.
    ```
    $ podman run \
        --rm \
        --publish="8080:8080" \
        --volume="metasource_db:/db" \
        --name="metasource" \
        --detach metasource:latest \
        -loglevel info \
        -location /db \
        dispense
    ```
