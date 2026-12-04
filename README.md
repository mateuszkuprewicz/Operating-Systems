# Operating Systems exercises

This repository contains five small C projects built around operating-systems topics: directory traversal, processes and signals, memory mapping, threads, and network sockets. Each project has its own `Makefile` and can be built independently.

## Projects

### Directory Scan

Builds as `program`. It accepts one or more paths with `-p`, an optional recursion depth with `-d`, and an optional extension filter with `-e`. For example:

```sh
cd "Directory Scan"
make
./program -p . -d 2 -e .c
```

The `-o` option sends the listing to the file named by `L1_OUTPUTFILE` when that environment variable is set; otherwise, output goes to the terminal. Put `-o` at the end of the command. The current implementation lists entry paths and file types and it can list symbolic links.

### Processes and Signals

Builds as `program` and takes the number of child processes:

```sh
cd "Processes and Signals"
make
./program 4
```

The parent starts the children and signals which child should work. A `SIGUSR1` received by the parent moves work to the next child; `Ctrl+C` (`SIGINT`) tells the children to stop and write a PID-named text file before exiting.

### MMap

Builds as `program`. Pass it a file and the number of child processes:

```sh
cd MMap
make
./program file 4
```

The program maps the file into memory, prints its contents, and has child processes count byte values in separate portions of the mapping. They combine their counts in shared memory, protected by a process-shared mutex. A child may abort during reporting, in which case the parent reports that the calculation did not finish.

### Multi-thread Datagram Server

Builds as `server` and takes a UDP port:

```sh
cd "Multi-thread Datagram Server"
make
./server 9000
```

Send reports to that port in the form `XX YY P division-name`, where the coordinates are from `00` to `99`, and `P` is `0` (enemy) or `1` (ally). Four worker threads process reports from a shared, bounded stack and update a shared 100-by-100 map. The server also prints the map periodically. It runs until stopped.

### Tcp Linux Server

Builds as `program` and takes a TCP port:

```sh
cd "Tcp Linux Server"
make
./program 8888
```

The server tracks ownership of 20 cities, accepts up to four clients, and uses `epoll` to handle incoming connections and messages. A client sends four-byte updates such as `p05\n` (city 5 becomes Persian) or `g05\n` (city 5 becomes Greek). Ownership changes are sent to the other connected clients. On `Ctrl+C`, the server closes its clients and prints the final ownership list. A compiled client is included; run it with `./client <SERVER_ADDRESS> <PORT_NUMBER>`.

## Building

These are POSIX/Linux C programs. Build a project from its directory with `make`; the output executable is named `program` in all but the UDP project, which produces `server`. Use `make clean` in that directory to remove its executable.
