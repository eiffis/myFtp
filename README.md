# myFtp

An FTP server written in C. A single process serves many clients at once with `poll`, with no thread per client.

Project at Epitech Rennes, written against [RFC 959](https://www.rfc-editor.org/rfc/rfc959).

## Features

- Several simultaneous clients, handled by one `poll` loop (up to 256).
- Passive (`PASV`) and active (`PORT`) data connections.
- File upload and download, and directory listing.
- `CWD` resolves the requested path with `realpath` and refuses any directory outside the root given at startup.
- Anonymous login.

## Supported commands

| Command | Reply codes | What it does |
|---|---|---|
| `USER`, `PASS` | 331, 230, 530 | Log in (anonymous user) |
| `PWD`, `CWD`, `CDUP` | 257, 250, 200, 550 | Show or change the current directory |
| `LIST` | 150, 226, 425 | List the current directory over the data connection |
| `RETR` | 150, 226 | Download a file |
| `STOR` | 150, 226, 425 | Upload a file |
| `DELE` | 250, 550 | Delete a file |
| `PASV`, `PORT` | 227, 200 | Choose passive or active mode for the next transfer |
| `TYPE` | 200 | Set the transfer type |
| `NOOP`, `HELP`, `QUIT` | 200, 214, 221 | Keep-alive, help, disconnect |

Commands other than `USER`, `PASS`, `HELP`, `NOOP` and `QUIT` need a logged-in client and answer `530` otherwise. An unknown command gets `500`.

## How it works

```mermaid
flowchart LR
    A["poll()"] --> B{"Ready fd?"}
    B -->|listening socket| C[accept_new_connection]
    B -->|client socket| D[read_command]
    D --> E["parse line (CRLF)"]
    E --> F["commandTab lookup"]
    F --> G["command function"]
    G -->|RETR / STOR| H["fork: transfer on the data socket"]
```

- The listening socket and all client sockets are kept in one `pollfd` array that grows with `realloc`.
- Each client has its own state (`client_t`): login, root directory, current directory, data connection mode and port.
- Commands are found in a table of `{name, function}` pairs (`commandTab`), so adding a command means writing one function and one line in the table.
- `RETR` and `STOR` run the transfer in a child process, so a large file does not block the other clients.

## Build

```sh
make                # builds ./myftp (the Makefile uses epiclang)
make CC=gcc         # same, with gcc
```

## Run

```sh
./myftp <port> <path>
```

`<path>` is the directory served to the clients.

```sh
./myftp 4242 ./public
```

In another terminal:

```sh
ftp -n 127.0.0.1 4242
# or, with a raw connection:
nc -C 127.0.0.1 4242
USER Anonymous
PASS
PWD
```

## Limitations

- Only anonymous login is implemented, with an empty password.
- `PASV` always announces `127.0.0.1`, so passive mode only works on the same machine.
- File names in `STOR` and `RETR` are not checked against the root directory, unlike `CWD`.
- Only the first argument of a command is read, so file names with spaces are not supported.
- `LIST` runs `ls -l` through `popen`.

## Project structure

| Path | Role |
|---|---|
| `src/main.c`, `src/run_ftp.c` | Entry point and `poll` loop |
| `src/init/` | Server socket, client table and `poll` table setup |
| `src/utils/` | New connections, client and `pollfd` tables, command reading and dispatch |
| `src/commands/` | One file per FTP command, and the command table |
| `src/data/` | Opening the data connection (active or passive) |
| `include/myftp.h` | Structures and prototypes |
