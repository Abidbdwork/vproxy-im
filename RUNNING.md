# Running vproxy

This document provides a comprehensive guide to building, running, and managing the `vproxy` server.

## Table of Contents

- [Building from Source](#building-from-source)
- [Running the Server](#running-the-server)
  - [Foreground Mode (`run`)](#foreground-mode-run)
  - [Daemon Mode (`start`, `stop`, `restart`)](#daemon-mode-start-stop-restart)
- [Commands and Options](#commands-and-options)
  - [`run`](#run)
  - [`start`](#start)
  - [`restart`](#restart)
  - [`stop`](#stop)
  - [`ps`](#ps)
  - [`log`](#log)
  - [`self`](#self)
- [Proxy Types](#proxy-types)
  - [HTTP Proxy](#http-proxy)
  - [HTTPS Proxy](#https-proxy)
  - [SOCKS5 Proxy](#socks5-proxy)
- [Authentication](#authentication)
- [Extensions](#extensions)
  - [Session Extension](#session-extension)
  - [TTL Extension](#ttl-extension)
  - [Range Extension](#range-extension)
- [Examples](#examples)

## Building from Source

To build `vproxy` from source, you need to have a recent version of Rust and Cargo installed. You can find instructions on how to install Rust at [rust-lang.org](https://www.rust-lang.org/tools/install).

Once you have Rust and Cargo installed, you can build the project by running the following command in the root of the project directory:

```bash
cargo build --release
```

The compiled binary will be located at `target/release/vproxy`.

### Memory Allocators

`vproxy` supports several memory allocators, which can be enabled using features during the build process. The default allocator is `mimalloc`. To build with a different allocator, you can use the `--no-default-features` and `--features` flags.

For example, to build with `jemalloc`, you would run:

```bash
cargo build --release --no-default-features --features jemalloc
```

The available memory allocator features are:

- `mimalloc` (default)
- `jemalloc`
- `tcmalloc`
- `snmalloc`
- `rpmalloc`

## Running the Server

`vproxy` can be run in two modes: foreground and daemon.

### Foreground Mode (`run`)

The `run` command starts the server in the foreground. This is useful for development and debugging. To stop the server, you can press `Ctrl+C`.

```bash
vproxy run [OPTIONS] <COMMAND>
```

#### Options

- `--log <LOG>`: Sets the log level. Can be `trace`, `debug`, `info`, `warn`, or `error`. Defaults to `info`.
- `-b, --bind <BIND>`: The address to bind the server to. Defaults to `0.0.0.0:1080`.
- `-T, --connect-timeout <CONNECT_TIMEOUT>`: Connection timeout in seconds. Defaults to `10`.
- `-c, --concurrent <CONCURRENT>`: The maximum number of concurrent connections. Defaults to `1024`.
- `-i, --cidr <CIDR>`: The IP-CIDR to use for outgoing connections, e.g., `2001:db8::/32`.
- `-r, --cidr-range <CIDR_RANGE>`: The IP-CIDR range to use, e.g., `64`.
- `-f, --fallback <FALLBACK>`: A fallback IP address to use if no other address is available.

#### Proxy Types

The `run` command takes a subcommand that specifies the proxy type.

##### HTTP Proxy

```bash
vproxy run http [OPTIONS]
```

- `-u, --username <USERNAME>`: Sets the username for basic authentication.
- `-p, --password <PASSWORD>`: Sets the password for basic authentication.

**Example:**

```bash
vproxy run --bind 127.0.0.1:8101 -i 2001:470:70c6::/48 http -u test -p test
```

##### HTTPS Proxy

To run the HTTPS proxy, you need to provide a TLS certificate and a private key. You can generate a self-signed certificate and key for testing purposes using `openssl`:

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -sha256 -days 365 -nodes -subj "/C=US/ST=California/L=San Francisco/O=VProxy/OU=Test/CN=localhost"
```

This command will create two files: `cert.pem` (the certificate) and `key.pem` (the private key).

You can then start the HTTPS proxy like this:

```bash
vproxy run https --tls-cert cert.pem --tls-key key.pem
```

- `-u, --username <USERNAME>`: Sets the username for basic authentication.
- `-p, --password <PASSWORD>`: Sets the password for basic authentication.
- `--tls-cert <TLS_CERT>`: The path to the TLS certificate file.
- `--tls-key <TLS_KEY>`: The path to the TLS private key file.

##### SOCKS5 Proxy

```bash
vproxy run socks5 [OPTIONS]
```

- `-u, --username <USERNAME>`: Sets the username for SOCKS5 authentication.
- `-p, --password <PASSWORD>`: Sets the password for SOCKS5 authentication.

**Example:**

```bash
vproxy run --bind 127.0.0.1:8101 -i 2001:470:70c6::/48 socks5 -u test -p test
```

### Daemon Mode (`start`, `stop`, `restart`, `ps`, `log`)

On Unix-like systems, `vproxy` can be run as a daemon process. This allows the server to run in the background, detached from the terminal.

#### `start`

The `start` command starts the server as a daemon. It takes the same options as the `run` command.

```bash
sudo vproxy start [OPTIONS] <COMMAND>
```

**Example:**

```bash
sudo vproxy start -i 2001:470:e953::/48 http
```

#### `restart`

The `restart` command restarts the daemon. It can also take new arguments to change the configuration of the running daemon.

```bash
sudo vproxy restart [OPTIONS] <COMMAND>
```

#### `stop`

The `stop` command stops the daemon.

```bash
sudo vproxy stop
```

#### `ps`

The `ps` command shows the status of the daemon.

```bash
vproxy ps
```

#### `log`

The `log` command shows the logs of the daemon.

```bash
vproxy log
```

## Self-management (`self`)

`vproxy` can manage its own installation, including updating to the latest version and uninstalling itself.

### `self update`

The `self update` command checks for a new version of `vproxy` on GitHub and, if one is available, downloads and installs it.

```bash
vproxy self update
```

### `self uninstall`

The `self uninstall` command removes the `vproxy` binary and any associated files.

```bash
vproxy self uninstall
```

## Extensions

`vproxy` supports several extensions that can be used to modify the behavior of the proxy. These extensions are enabled by appending a suffix to the username.

### Session Extension

The session extension allows you to use a fixed IP address for a series of requests. To use the session extension, append `-session-id` to the username, where `id` is an arbitrary random value (e.g., `username-session-123456`). As long as the session ID remains the same, the IP address will not change.

### TTL Extension

The TTL (Time to Live) extension allows you to change the IP address after a certain number of requests. To use the TTL extension, append `-ttl-n` to the username, where `n` is the number of requests to make before changing the IP address (e.g., `username-ttl-2`).

### Range Extension

The range extension allows you to use a fixed CIDR range for a series of requests. To use the range extension, append `-range-id` to the username, where `id` is an arbitrary random value (e.g., `username-range-123456`). You must also set the `--cidr-range` startup parameter.

## Examples

Here are some examples of how to use `vproxy` with `curl`.

### HTTP Proxy Session

This example starts an HTTP proxy on port 8101 with a /48 IPv6 subnet. It uses basic authentication with the username `test` and password `test`.

```bash
vproxy run --bind 127.0.0.1:8101 -i 2001:470:70c6::/48 http -u test -p test
```

To use the session extension, you can make requests like this:

```bash
# Using session ID 123456789
$ for i in `seq 1 10`; do curl -x "http://test-session-123456789:test@127.0.0.1:8101" https://api6.ipify.org; done
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5

# Using a different session ID
$ for i in `seq 1 10`; do curl -x "http://test-session-987654321:test@127.0.0.1:8101" https://api6.ipify.org; done
2001:470:70c6:41d0:14fd:d025:835a:d102
2001:470:70c6:41d0:14fd:d025:835a:d102
2001:470:70c6:41d0:14fd:d025:835a:d102
```

### SOCKS5 Proxy Session

This example starts a SOCKS5 proxy on port 8101 with a /48 IPv6 subnet.

```bash
vproxy run --bind 127.0.0.1:8101 -i 2001:470:70c6::/48 socks5 -u test -p test
```

To use the session extension with SOCKS5, you can use the `socks5h` scheme:

```bash
$ for i in `seq 1 3`; do curl -x "socks5h://test-session-123456789:test@127.0.0.1:8101" https://api6.ipify.org; done
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5
```

### TTL Proxy Session

This example shows how to use the TTL extension with a SOCKS5 proxy. The IP address will change after every 2 requests.

```bash
vproxy run --bind 127.0.0.1:8101 -i 2001:470:70c6::/48 socks5 -u test -p test
```

```bash
$ for i in `seq 1 3`; do curl -x "socks5h://test-ttl-2:test@127.0.0.1:8101" https://api6.ipify.org; done
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5
2001:470:70c6:93ee:9b7c:b4f9:4913:22f5
2001:470:70c6:93ee:9b7c:b4f9:4913:22f6

$ for i in `seq 1 3`; do curl -x "socks5h://test-ttl-2:test@127.0.0.1:8101" https://api6.ipify.org; done
2001:470:70c6:41d0:14fd:d025:835a:d102
2001:470:70c6:41d0:14fd:d025:835a:d102
2001:470:70c6:41d0:14fd:d025:835a:d105
```
