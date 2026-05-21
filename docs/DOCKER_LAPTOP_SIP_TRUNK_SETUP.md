# Laptop Docker Setup with SIP Trunk Credentials

This guide is for running Asterisk AI Voice Agent (AAVA) in Docker on a laptop while using SIP trunk credentials from your carrier.

The key rule is:

> Put SIP trunk credentials in Asterisk/FreePBX, not in AAVA.

AAVA connects to Asterisk through ARI and handles AI call control/audio. Asterisk/FreePBX registers to your SIP provider and owns inbound/outbound trunk routing.

## 1. Choose your topology

### Option A: AAVA on laptop, FreePBX/Asterisk elsewhere

Use this when your SIP trunk is configured on a FreePBX VM, PBX appliance, cloud PBX, or another Linux host.

Required network paths:

| Direction | Port | Purpose |
|-----------|------|---------|
| Laptop AAVA -> Asterisk | TCP 8088, or your `ASTERISK_ARI_PORT` | ARI HTTP/WebSocket |
| Asterisk -> Laptop AAVA | TCP 8090 | AudioSocket transport |
| Asterisk <-> Laptop AAVA | UDP 18080, or configured RTP range | ExternalMedia RTP transport |

Use a stable LAN, VPN, or WireGuard/Tailscale address for the laptop. Avoid public internet exposure unless you have firewall rules, TLS, and authentication in place.

### Option B: AAVA and Asterisk on the same Linux laptop

This is the simplest Docker networking path because the default `docker-compose.yml` uses `network_mode: host`.

Use:

```env
ASTERISK_HOST=127.0.0.1
```

### Option C: Docker Desktop on macOS/Windows

Docker Desktop is best-effort for this project. The containers may run, but telephony audio paths can be harder because Asterisk must call back into the laptop.

Recommended approach:

1. Run FreePBX/Asterisk in a Linux VM, cloud host, or PBX appliance.
2. Run AAVA containers on the laptop.
3. Connect the two over LAN/VPN.
4. Set the advertise host variables below to the laptop IP that Asterisk can reach.

## 2. Configure the SIP trunk in FreePBX/Asterisk

Do this on the PBX, outside this repository.

In FreePBX:

1. Go to `Connectivity -> Trunks`.
2. Add or edit a PJSIP trunk.
3. Enter your carrier's SIP trunk values:
   - SIP server / registrar
   - Username / auth ID
   - Password
   - DID / caller ID rules
   - Codec and NAT options recommended by your carrier
4. Set inbound routes to send calls to the dialplan/context that enters AAVA.
5. Set outbound routes so calls from your chosen internal extension identity can use the trunk.
6. Click `Apply Config`.

Do not add SIP trunk username/password values to `.env`, `config/ai-agent.yaml`, Docker Compose, or the Admin UI environment page.

## 3. Configure AAVA `.env`

Copy the example and let preflight generate local secrets:

```bash
cp .env.example .env
sudo ./preflight.sh --apply-fixes
```

Edit `.env` with ARI credentials from FreePBX, not SIP trunk credentials:

```env
ASTERISK_HOST=192.168.1.50
ASTERISK_ARI_PORT=8088
ASTERISK_ARI_USERNAME=AIAgent
ASTERISK_ARI_PASSWORD=replace-with-your-ari-password
```

If Asterisk is remote from the laptop, also set the address Asterisk should use to reach the laptop:

```env
# Pick the one that matches your configured transport.
AUDIOSOCKET_ADVERTISE_HOST=192.168.1.25
EXTERNAL_MEDIA_ADVERTISE_HOST=192.168.1.25
```

Use the laptop LAN/VPN IP, not `127.0.0.1`, for remote Asterisk.

If you will place outbound calls through your existing FreePBX routes, set the outbound identity values. The SIP trunk still stays in FreePBX:

```env
AAVA_OUTBOUND_EXTENSION_IDENTITY=6789
AAVA_OUTBOUND_DIAL_CONTEXT=from-internal
AAVA_OUTBOUND_PBX_TYPE=freepbx
```

## 4. Start Docker services

Start the Admin UI first:

```bash
docker compose -p asterisk-ai-voice-agent up -d --build --force-recreate admin_ui
```

Open:

```text
http://localhost:3003
```

Default login is `admin` / `admin`. Change it immediately.

Complete the Setup Wizard, then start the engine:

```bash
docker compose -p asterisk-ai-voice-agent up -d --build ai_engine
```

Verify health:

```bash
curl http://localhost:15000/health
docker compose -p asterisk-ai-voice-agent logs ai_engine --tail=100
```

If the Admin UI says containers are running but unreachable on Docker Desktop or another best-effort host, set health check URLs in `.env` to addresses reachable from the `admin_ui` container. Examples:

```env
# Linux host-network default:
HEALTH_CHECK_AI_ENGINE_URL=http://127.0.0.1:15000/health

# Docker Desktop / bridge-network experiments may need one of these:
# HEALTH_CHECK_AI_ENGINE_URL=http://host.docker.internal:15000/health
# HEALTH_CHECK_AI_ENGINE_URL=http://ai_engine:15000/health
```

Recreate `admin_ui` after changing `.env`:

```bash
docker compose -p asterisk-ai-voice-agent up -d --force-recreate admin_ui
```

## 5. Connect the FreePBX dialplan to AAVA

Use the Setup Wizard or the CLI to generate dialplan snippets. The FreePBX integration guide has the full walkthrough:

- [FreePBX Integration Guide](FreePBX-Integration-Guide.md)
- [Transport Compatibility](Transport-Mode-Compatibility.md)

For a first inbound test, route a DID or test extension into the AAVA Stasis application. For outbound calling, verify the FreePBX outbound route works from a normal extension before testing AAVA scheduled calls.

## 6. Security checklist

- Keep SIP trunk credentials only in FreePBX/Asterisk.
- Keep ARI credentials and AI provider API keys only in `.env`.
- Do not commit `.env`.
- Restrict Admin UI port `3003`.
- Restrict ARI port `8088` to the laptop/VPN.
- Restrict AudioSocket/RTP ports to the Asterisk host.
- Prefer VPN/private networking over public IP exposure.

## 7. Troubleshooting quick checks

From the laptop:

```bash
curl "http://<asterisk-host>:8088/ari/api-docs/resources.json"
agent check
```

From Asterisk/FreePBX:

```bash
asterisk -rx "module show like res_ari"
asterisk -rx "module show like app_audiosocket"
asterisk -rx "pjsip show registrations"
asterisk -rx "pjsip show endpoints"
```

If ARI connects but calls have no audio, re-check:

- Laptop advertise host variables.
- Firewall rules for TCP 8090 or UDP 18080.
- `external_media.allowed_remote_hosts` when using RTP.
- Whether Asterisk can route to the laptop IP over LAN/VPN.
