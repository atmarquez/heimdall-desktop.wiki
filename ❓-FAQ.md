# FAQ

## Why are TLS certificates not included?
For security reasons. Certificates must be generated per machine/environment.

## Does the app require Internet access?
No. It works fully offline unless the HTTP server is enabled.

## Is Python required?
Only when running from source. The executable does not require Python.

## Can I automate execution remotely?
Yes, via the integrated HTTP/HTTPS server.

## Is this safe for enterprise use?
Yes, when properly configured. TLS and whitelist options are provided.

## Where are logs stored?
Logs are created at runtime in the configured log directory.

## Can I use it without the server?
Yes, the server is optional and disabled by default.