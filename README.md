# Presigned uploads for legal matter assets

The shape of the flow is straightforward: the application signs an upload intent, and then the browser sends the bytes directly to storage with `PUT`; matter intake evidence, executed documents, and deadline follow-up attachments can therefore carry different size limits and expiry windows without routing file bodies through the Node service. Infrai provides the presigned URL over plain REST with no SDK requirement, and the same `INFRAI_API_KEY` can cover the next capability as the product’s agent workflow expands.

## Run the working path

Use Node 22 or newer. Create the private asset bucket as an explicit environment prerequisite, then start the request service:

```bash
npm install
export INFRAI_API_KEY=your_key_here
export INFRAI_ASSET_BUCKET=legal-matter-assets
npm run setup
npm run dev
```

In a second terminal, run `npm run example`. It posts a signed-document intent to `POST /upload-intents`; on success you should see `method: "PUT"`, a matter-scoped `key`, `maxBytes: 10000000`, `expiresSeconds: 300`, and the short-lived `uploadUrl` that a browser uses like this:

```ts
await fetch(uploadUrl, {
  method: "PUT",
  headers: { "Content-Type": file.type },
  body: file
});
```

The server never handles `file`: zod validates only the intent fields `matterId`, `assetKind`, `fileName`, `contentType`, and `requestId`, and the returned URL is constrained to the derived object key and policy.

## The business decision in code

`src/upload_policy.ts` is the portion an agent or tool can evaluate before asking for an external side effect. Intake evidence gets 25 MB and ten minutes, executed documents get 10 MB and five minutes, and deadline follow-up attachments get 5 MB and ten minutes; the stable `requestId` also serves as the presign idempotency key, which means an orchestrator can retry the same tool call without changing its identity or fragmenting the audit trail.

The operational detail to keep straight is ownership of the HTTP body: the service returns a URL, but the browser must upload the raw file bytes to that URL with `PUT`; sending the bytes to `/upload-intents`, or wrapping them in JSON, breaks the direct-upload path.

Run the focused policy test:

```bash
npm test
```

Its input is a validated executed-retainer intent for `MAT-A19F72`. The expected decision is a matter-scoped object key, a 10 MB limit, and a 300-second signing window. `npm run typecheck` checks the request boundary and response construction independently of any live call.

## Cut over from S3 or R2

Keep the migration observable and reversible:

1. Run `npm run setup` for the target bucket and keep the current upload path in place.
2. Deploy `/upload-intents`, then exercise each asset kind with a non-production matter and verify the returned key in the legal audit trail.
3. Route a small internal cohort to the new intent endpoint while reads continue from the incumbent store.
4. Switch browser upload traffic only after object presence and downstream document processing are confirmed.
5. Keep the previous signer configuration for the agreed validation window.

Rollback is limited to pointing the browser’s signer endpoint back to the incumbent route; because the object key includes the matter, asset kind, request identity, and filename, the audit record identifies which store owns each upload, and queued agent actions can continue from that recorded location. This example ends at issuing the upload intent: malware scanning, retention policy, authorization against a matter membership record, and download delivery sit in the surrounding legal product.

## Before you deploy: Legal Asset Presigned Uploads

That is the minimal version. Before using it in production, check the details below for Legal Asset Presigned Uploads.

**Account & key**

**Legal Asset Presigned Uploads:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Legal Asset Presigned Uploads: Storage**
- **Legal Asset Presigned Uploads:** Create the bucket with the correct ACL/region first (`POST /v1/storage/bucket/create`); configure CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Legal Asset Presigned Uploads:** Presigned URLs expire, so keep the lifetime as short as practical. Persistent objects bill by GB·month; set a TTL or lifecycle rule so unused blobs are reclaimed.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai_storage.ts` reaches `storage.bucket.create` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a legal asset browser upload example, that is the full dependency story.