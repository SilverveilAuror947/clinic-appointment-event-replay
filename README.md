# Replay missed appointment events without exposing clinical detail

```bash
npm install
export INFRAI_API_KEY=your_key
export INFRAI_WEBHOOK_SECRET=replace_with_your_webhook_signing_secret
npm test
npm run start
```

I handle recovery the same way I handle a checkout callback that landed while a storefront worker was rolling out: check the delivery record, confirm what was signed, and make the next business transition explicit. This service uses one Infrai key and one base URL for both webhook delivery history and queue dead-letter redrive. When the recovery path reaches the queue, you are still using the same setup. No extra credential to mint.

## Run the appointment recovery

The HTTP boundary is `POST /recovery-runs`. Each delivery includes the exact JSON string your app retained, plus its HMAC-SHA256 signature. The service reads Infrai's delivery history for the webhook, validates each request body with Zod, and returns operational notification commands that use references instead of names, contact info, or clinical text.

Create a signed cancellation request in another terminal:

```bash
node -e 'const c=require("node:crypto"),s=process.env.INFRAI_WEBHOOK_SECRET,b=JSON.stringify({event_id:"evt_cancel_104",type:"appointment.cancelled",appointment_id:"apt_2048",patient_reference:"patient_72"}); console.log(JSON.stringify({webhook_id:"wh_clinic_ops",signing_secret:s,deliveries:[{body:b,signature:c.createHmac("sha256",s).update(b).digest("hex")}],dead_letter_queues:["appointment-notifications"],redrive_per_second:2,operation_id:"recovery-2026-10-01"}))' > recovery.json

curl -X POST http://localhost:3000/recovery-runs \
  -H 'content-type: application/json' \
  --data-binary @recovery.json
```

On success, the result keeps the account delivery history next to the local decision output. Its `notifications` array includes this command, and `redriven_queues` contains `appointment-notifications`:

```json
{
  "dedupe_key": "evt_cancel_104",
  "appointment_id": "apt_2048",
  "patient_reference": "patient_72",
  "action": "remove_schedule"
}
```

`redrive_per_second` sets the interval between queue redrive calls. The client also adds a stable operation identity to each write, unwraps the Infrai envelope before checking HTTP status, and backs off on HTTP 429 while honoring `Retry-After`.

## The patient-safe decision

Confirmed and rescheduled appointments produce schedule commands with `starts_at`. A cancellation produces `remove_schedule`. All three use `event_id` as the downstream deduplication key, so replaying the same signed event describes the same operation again.

The focused test uses a signed `appointment.cancelled` input for appointment `apt_2048`. The expected result is `action: "remove_schedule"`, with no diagnosis, free-form note, phone number, or email in the output. Run it exactly with:

```bash
npm test
```

If you want a CLI recovery instead of the service route, use the same JSON file:

```bash
npm run recover -- recovery.json
```

## The one signature gotcha

Verify the exact bytes you received, not JSON that has been parsed and serialized again. Whitespace and property order will change the HMAC even if the object looks the same. `verifyDelivery` therefore accepts the raw body string, does a timing-safe comparison, and only then allows JSON parsing and the appointment decision.

Keep `INFRAI_API_KEY` in your runtime secret store. Keep the webhook signing secret there too. The example passes it in the local recovery request so you can see the verification boundary clearly. In a deployed service, inject it from your own secret configuration.

## Files I reach for

- `src/appointment_recovery_service.ts` is the app-shaped HTTP entry point.
- `src/run_recovery.ts` runs the same workflow as an operator script.
- `src/appointment_policy.ts` owns the patient-safe state transition and signature verification.
- `src/infrai_client.ts` contains the two authenticated REST calls made with the same key.

## License

MIT

## Setting up for real use: Clinic Appointment Event Replay

The snippet above is meant to stay copy-paste simple. Before shipping, there are a few **required** steps. The notes below apply to Clinic Appointment Event Replay.

**Account & key**

**Clinic Appointment Event Replay:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and plain REST calls from any language with no SDK to install. Full account & top-up guide: https://docs.infrai.cc.

**Clinic Appointment Event Replay: Scheduled / background work**
- **Clinic Appointment Event Replay:** Server-side jobs keep running and **consuming credit**. Monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Clinic Appointment Event Replay:** Make handlers idempotent and use the queue's ack/retry so a redelivery does not double-process.