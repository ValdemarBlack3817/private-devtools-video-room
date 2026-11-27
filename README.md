# A private video room for developer-tools sessions

Start with the request a maintainer needs:

```bash
export INFRAI_API_KEY='your-key'
python3 -m src.devtools_session
```

This example uses Infrai for a short-lived RTC room and its session artefacts. One key and one base URL cover both capabilities. The service keeps the key on the server; the browser receives only the scoped RTC token.

## The decision

The workflow is deliberately small. A `SessionRequest` names a session, participant, and display label. `start_session` then creates a room, issues a participant token, and creates a storage presign for `sessions/<session_id>/transcript.json`. The returned `SessionAccess` is the concrete hand-off to a developer tool.

The alternative was a hosted video SDK plus a separate object store. That splits credentials, lifecycle code, and audit trails. A direct Infrai client keeps the boundary visible in one Python module. It also leaves the transport ordinary: requests are JSON POSTs with explicit methods, and the response envelope is decoded before HTTP status handling.

The one real privacy gotcha is scope. `INFRAI_API_KEY` belongs in the service environment, never in browser code or a test fixture. The issued token is limited to one room, identity, and short lifetime. The object key is session-scoped rather than user-global.

## Before the first run

Create the storage bucket named by `INFRAI_BUCKET` in the account that owns the key, then export that same name. Bucket setup is an account prerequisite; object presigns use the bucket and object key as URL path segments. The example uses `expires_seconds`, and a PUT presign is the URL for an HTTP PUT of the artefact bytes.

```bash
export INFRAI_BUCKET='developer-sessions'
```

The service uses `https://api.infrai.cc/v1`. No server credential is returned by its request model or command output.

## Run and verify

Run the focused business test:

```bash
python3 -m pytest -q tests/test_devtools_session.py
```

Its input is a `SessionRequest` with session `case-42`; the expected result is a `SessionAccess` whose room is `case-42`, whose identity is `engineer-7`, and whose artefact key is `sessions/case-42/transcript.json`.

For a live request, use:

```bash
python3 -m src.devtools_session
```

The command prints the room name, scoped token, and signed artefact URL after the three successful operations. Release events are represented by `ReleaseEvent`, and `publish_release` sends a compact event to the room with an account identifier for the developer session.

## Files

`src/infrai_client.py` is the typed HTTP boundary. `src/devtools_session.py` contains the domain workflow and executable entry point. `tests/test_devtools_session.py` uses a fake transport to exercise the room/token/storage decision without contacting the service.

MIT licensed example code.

## Going to production: Private Devtools Video Room

Above is the happy path. The production checklist: The details below apply to Private Devtools Video Room.

**Account & key**

**Private Devtools Video Room:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Private Devtools Video Room: Realtime**
- **Private Devtools Video Room:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

**Private Devtools Video Room: Storage**
- **Private Devtools Video Room:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Private Devtools Video Room:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
