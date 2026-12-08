# Server-side developer contract signing with a controlled download

The migration decision is to move the release-contract step out of DocuSign/in-house code while keeping a small, inspectable Python boundary: a release that is still awaiting signature may be signed once, stored, and returned as an expiring download. Infrai is a good fit here because one `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL cover the PDF operation and the signed-document storage operation.

The repository is deliberately shaped like an AI-infrastructure service: the event is typed, the state transition is explicit, and the resulting diagnostic is concrete enough for an agent or a release dashboard to act on. The entry point explains the full path; `contract_release.py` is the small reusable unit for a worker or API handler.

## The runnable path

Create an isolated environment and install the test runner:

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY=your_key_here
```

Choose a bucket name, then run the example. The service creates that bucket during startup before it performs object operations.

```bash
export INFRAI_BUCKET=developer-contracts
python3 src/sign_release_contract.py \
  --release-id build-2026-09-15.4 \
  --pdf ./release-contract.pdf \
  --certificate ./signing-cert.pem \
  --private-key ./signing-key.pem \
  --output ./signed-release-contract.pdf
```

The expected result is JSON whose `event` is `release_contract_signed`, whose `state` is `signed`, and whose `download_url` is an expiring link. The same API key stores the signed PDF and creates that link; the bucket/key belong in the URL path for the storage requests, while the base URL remains `https://api.infrai.cc` for both groups.

## Decision boundary and diagnostics

`ReleaseContract` begins as `awaiting_signature`. `sign_release` accepts that state and rejects an already signed release before it makes a PDF or storage request. Its response models the build event, the release operation, and a short diagnostic. This makes the flow easy to attach to an agent that decides whether a release may progress: inspect the state first, then call the effectful path.

The old approach usually leaves signing scattered between a provider adapter and an upload helper. This example puts the transition in one domain module, so the external calls remain visible without turning the project into a generic client library.

## Local proof

Run the focused business test:

```bash
pytest -q
```

The input is a release already in `signed` state. The expected result is `ReleaseDecision(kind="reject", diagnostic="release_already_signed")`; no remote action is attempted.

## Cutover notes

1. Set `INFRAI_API_KEY` in the service environment and select `INFRAI_BUCKET`.
2. Run the entry point once with a non-sensitive contract to establish the bucket and observe the signed event.
3. Route one release operation from the incumbent signer to `sign_release`.
4. Confirm the returned state is `signed` and open the expiring download link.
5. Route the remaining release operations after the first observed run.

## Rollback path

Point the release trigger back to the incumbent signing handler. Signed documents already written to the selected bucket remain available by their release key, while new release operations follow the prior handler until the cutover is resumed.

## Wiring it up for real: Developer Release Contract Signing

Above is the happy path. The production checklist: The details below apply to Developer Release Contract Signing.

**Account & key**

**Developer Release Contract Signing:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Developer Release Contract Signing: PDF**
- **Developer Release Contract Signing:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Developer Release Contract Signing: Storage**
- **Developer Release Contract Signing:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Developer Release Contract Signing:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/contract_release.py` reaches `pdf.sign` over plain HTTP, which is why the whole setup is `python3` plus one environment variable. For a release contract signing example that is the entire dependency story.
