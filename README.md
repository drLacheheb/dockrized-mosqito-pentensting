# Secure Mosquitto MQTT Broker with Docker & TLS

This practical shows how to run a secure Mosquitto MQTT broker locally with Docker and TLS so students can experiment with encrypted MQTT traffic without installing a broker system-wide.

**Learning goals:**

- Run Mosquitto using Docker and Docker Compose
- Create username/password authentication for MQTT
- Generate and use TLS certificates (self-signed) for secure MQTT (port 8883)
- Verify encrypted traffic with Wireshark

## Prerequisites

- Docker Desktop installed and running (Windows)
- PowerShell (pwsh) or Windows Terminal
- Wireshark (optional, for packet inspection)

All example commands below assume you run them from the course workspace root in PowerShell (Windows). Adjust paths for other shells.

## 1. Project layout

Create the folders for Mosquitto configuration, data, logs and certificates:

```powershell
mkdir mosquitto\config,mosquitto\data,mosquitto\log,mosquitto\certs
```

Resulting structure:

```
mosquitto/
├── config/
├── data/
├── log/
└── certs/
```

## 2. Create a minimal Mosquitto configuration

Create `mosquitto\config\mosquitto.conf` with the following content:

```conf
listener 1883
allow_anonymous false
password_file /mosquitto/config/passwd
persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log
```

This enables authentication and persistence (but no TLS yet).

## 3. Add a username/password

Use the containerized `mosquitto_passwd` to create `passwd` inside the `config` folder so you do not need Mosquitto locally:

```powershell
docker run --rm -it -v "${PWD}/mosquitto/config:/mosquitto/config" eclipse-mosquitto:latest mosquitto_passwd -c /mosquitto/config/passwd myuser
```

When prompted, enter the password (example class password: `studentpass`). To add more users later, omit the `-c` flag.

## 4. Generate a self-signed TLS certificate

Generate a self-signed certificate (valid 365 days) inside the `certs` folder using an Alpine container with OpenSSL:

```powershell
docker run --rm -it -v "${PWD}/mosquitto/certs:/certs" -w /certs alpine sh -c "apk add openssl && openssl req -new -x509 -days 365 -nodes -keyout server.key -out server.crt -subj '/CN=host.docker.internal'"
```

This produces `server.crt` and `server.key` inside `mosquitto/certs`.

Notes:

- We use `host.docker.internal` as the certificate common name so clients running on the host can validate the cert against that hostname.
- For production use, obtain a CA-signed certificate instead.

## 5. Enable TLS in Mosquitto configuration

Append a secure listener to `mosquitto/config/mosquitto.conf`:

```conf
listener 8883
certfile /mosquitto/certs/server.crt
keyfile /mosquitto/certs/server.key
```

The file now contains the original `1883` listener plus the secure `8883` listener.

## 6. Docker Compose file

Create `docker-compose.yml` in the repository root:

```yaml
version: "3.8"
services:
  mosquitto:
    image: eclipse-mosquitto:latest
    ports:
      - "1883:1883" # Insecure (for testing only)
      - "8883:8883" # Secure TLS
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - ./mosquitto/data:/mosquitto/data
      - ./mosquitto/log:/mosquitto/log
      - ./mosquitto/certs:/mosquitto/certs
    restart: unless-stopped
```

## 7. Fix file ownership inside the container (Windows)

Mosquitto expects certificate files to be readable by the mosquitto user. Set ownership inside a small container:

```powershell
docker run --rm -v "${PWD}/mosquitto/certs:/certs" alpine sh -c "chown 1883:1883 /certs/server.*"
```

This ensures Mosquitto can read the cert/key.

## 8. Start the broker

```powershell
docker-compose up -d
```

Follow logs to confirm the broker started and the TLS listener is active:

```powershell
docker-compose logs -f
```

Look for lines indicating the secure listener (port 8883) is bound.

## 9. Verify encrypted MQTT traffic with Wireshark (optional)

1. Open Wireshark as Administrator
2. Select the loopback / appropriate interface
3. Use capture filter: `tcp port 8883`
4. Start capture and observe TLS handshake packets when clients connect

You should see `Client Hello`, `Server Hello`, `Certificate` and then encrypted `Application Data`.

## 10. Test publish/subscribe with TLS (PowerShell examples)

Open two PowerShell terminals from the repository root.

Terminal A (subscribe):

```powershell
docker run --rm -it -v "${PWD}/mosquitto/certs:/certs" eclipse-mosquitto:latest mosquitto_sub -h host.docker.internal -p 8883 -u myuser -P studentpass -t "classroom/topic" --cafile /certs/server.crt --insecure
```

Terminal B (publish):

```powershell
docker run --rm -v "${PWD}/mosquitto/certs:/certs" eclipse-mosquitto:latest mosquitto_pub -h host.docker.internal -p 8883 -u myuser -P studentpass -t "classroom/topic" -m "Secret Grade: A+" --cafile /certs/server.crt --insecure
```

If everything is configured correctly, Terminal A will print the published message.

Tip: `--insecure` is used here because the certificate is self-signed; remove it once you use a CA-signed certificate.

## Troubleshooting

Common issues and fixes:

- "Protocol error" (TLS handshake failure):

  - Regenerate the certificate ensuring the CN matches the hostname used by clients (`host.docker.internal`), or use `--insecure` for testing.

- Broker not listening on 8883:

  - Check `docker-compose logs` for config parse errors.
  - Ensure `certfile` and `keyfile` paths in `mosquitto.conf` are correct.

- Permissions errors accessing certificate files:
  - Re-run the ownership fix (step 7) or ensure the container has access to mounted certs.

## Cleanup

Stop and remove the broker and containers:

```powershell
docker-compose down
```

Remove generated files if you want a clean workspace:

```powershell
Remove-Item -Recurse mosquitto
```

## Deliverables (what students must submit)

- `mosquitto/config/mosquitto.conf` (configured for TLS)
- The generated `mosquitto/certs/server.crt` and `server.key` (or notes about how they were generated)
- Short report (markdown or PDF) containing:
  - Steps followed and commands used
  - Screenshots of Wireshark showing TLS handshake (or explanation if Wireshark not used)
  - Confirmation of a successful publish/subscribe session

## Grading rubric (suggested)

- Functionality (50%): broker runs, authentication works, TLS listener active and usable
- Documentation (25%): clear steps, screenshots, and explanations
- Security considerations (15%): correct certificate CN, use of `--cafile`, explanation of `--insecure`
- Extra (10%): automation script, multi-user setup, or CA-signed cert implementation

## Extensions (optional)

- Replace self-signed certs with CA-signed certificates
- Add Mosquitto ACLs to restrict topics per user
