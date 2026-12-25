# Project 1 – HTTPS from scratch

A minimal HTTPS server written with the Python standard library, used to study how TLS protects HTTP traffic.

## What it shows
- Creating a self-signed TLS certificate with OpenSSL
- Wrapping a TCP server socket with TLS (`ssl.SSLContext`, TLS 1.2 minimum)
- A small JSON API (`/` and `/status`) that simulates a device
- Basic request logging (timestamp, client IP, path) as a first step towards auditability
- Comparing plain HTTP and HTTPS traffic in Wireshark

## Run
```bash
# 1. Create a self-signed certificate (valid for "localhost")
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem \
  -days 365 -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"

# 2. Start the server
python https_server.py

# 3. In another terminal
curl --cacert cert.pem https://localhost:8443/status
curl -v --cacert cert.pem https://localhost:8443/      # -v shows the TLS handshake
```

Never commit `key.pem` to GitHub (add it to `.gitignore`).

## Observations

After performing the experiment, I used Wireshark
to capture and compare HTTPS and HTTP traffic on
the loopback interface.

### 1. TLS Version and Cipher Suite Negotiated

I observed that the HTTPS connection successfully
used TLS 1.3. The TLS version was visible in the
Wireshark Protocol column.

The connection was established successfully, and
encrypted Application Data packets were exchanged
between the client and server.

The exact cipher suite can be identified from the
Server Hello packet details in Wireshark.

### 2. Messages Seen in the TLS Handshake

During the HTTPS connection, I observed the
following messages in Wireshark:

- Client Hello: The client initiated the TLS handshake.
- Server Hello: The server responded and agreed
  on the connection parameters.
- Change Cipher Spec: This message appeared
  during the TLS connection setup.
- Application Data: After the handshake, encrypted
  application data was exchanged.

These messages helped me understand how a secure
connection is established before data transfer.

#### HTTPS Wireshark Capture

![HTTPS Capture](screenshots/https-wireshark.png)

### 3. Difference Between HTTP and HTTPS Captures

First, I captured HTTPS traffic using Wireshark.
The packets showed TLS handshake messages and
encrypted Application Data. The actual JSON
response was not directly readable.

After that, I temporarily disabled TLS socket
wrapping in my Python server and sent a normal
HTTP request using curl.

This time, Wireshark displayed HTTP/1.1 and
a 200 OK response. I could also read the JSON
response directly in the packet details.

The response contained the following information:

- Device: demo-device-01
- Status: online

#### HTTP Wireshark Capture

![HTTP Capture](screenshots/https-wireshark.png)

### Conclusion

Through this experiment, I understood the practical
difference between HTTP and HTTPS.

HTTP sends data in readable form, while HTTPS
uses TLS encryption to protect the transmitted
application data.

Wireshark helped me observe this difference
directly by comparing both captures.
