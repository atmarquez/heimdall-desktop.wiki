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

## You see the following error: '[ERROR] server.http: Server error: [WinError 10013] Attempt to access a socket not permitted by your access permissions'
The configured HTTP listening port is already in use by another process. Change the assigned server port.

## You see the following error: RuntimeError: 'DPAPI: could not decrypt the secret or NameError'
The token key stored in config.json could not be decrypted. You must generate a new one in the "Server" tab.