# Replay missed appointment events without exposing clinical detail

```bash
npm install
export INFRAI_API_KEY=your_key
export INFRAI_WEBHOOK_SECRET=replace_with_your_webhook_signing_secret
npm test
npm run start
```

I approach recovery the same way I handle a checkout callback that arrived while a storefront worker was being deployed: inspect the delivery record, verify what was signed, and make the next business transition explicit. This service uses one Infrai key and one base URL for both the account webhook history and queue dead-letter redrive. There is no second credential to provision when the recovery run reaches the queue.

## Run the appointment recovery

The HTTP boundary is `POST /recovery-runs`. Each delivery contains the exact JSON string retained by your application and its HMAC-SHA256 signature. The service checks Infrai's delivery history for the webhook, validates every request body with Zod, and returns operational notification commands that carry references rather than names, contact details, or clinical text.

Create a signed cancellation request in another terminal:

```bash
node -e 'const c=require("node:crypto"),s=process.env.INFRAI_WEBHOOK_SECRET,b=JSON.stringify({event_id:"evt_cancel_104",type:"appointment.cancelled",appointment_id:"apt_2048",patient_reference:"patient_72"}); console.log(JSON.stringify({webhook_id:"wh_clinic_ops",signing_secret:s,deliveries:[{body:b,signature:c.createHmac("sha256",s).update(b).digest("hex")}],dead_letter_queues:["appointment-notifications"],redrive_per_second:2,operation_id:"recovery-2026-10-01"}))' > recovery.json

curl -X POST http://localhost:3000/recovery-runs \
  -H 'content-type: application/json' \
  --data-binary @recovery.json
```

The successful result keeps the account delivery history beside the local decisions. Its `notifications` array contains this command, and `redriven_queues` contains `appointment-notifications`:

```json
{
  "dedupe_key": "evt_cancel_104",
  "appointment_id": "apt_2048",
  "patient_reference": "patient_72",
  "action": "remove_schedule"
}
```

`redrive_per_second` controls the interval between queue redrive calls. The client also attaches a stable operation identity to each write, decodes the Infrai envelope before evaluating HTTP status, and backs off on HTTP 429 while honoring `Retry-After`.

## The patient-safe decision

Confirmed and rescheduled appointments produce schedule commands with `starts_at`. A cancellation produces `remove_schedule`. All three use `event_id` as the downstream deduplication key, so replaying the same signed event describes the same operation.

The focused test uses a signed `appointment.cancelled` input for appointment `apt_2048`. The expected result is `action: "remove_schedule"`, with no diagnosis, free-form note, phone number, or email in the output. Run it exactly with:

```bash
npm test
```

For a command-line recovery instead of the service route, use the same JSON file:

```bash
npm run recover -- recovery.json
```

## The one signature gotcha

Verify the bytes you received, not JSON that has been parsed and serialized again. Whitespace and property order change the HMAC even when the object looks equivalent. `verifyDelivery` therefore accepts the raw body string, performs a timing-safe comparison, and only then allows JSON parsing and the appointment decision.

Keep `INFRAI_API_KEY` in your runtime secret store. Keep the webhook signing secret there as well; the example includes it in the local recovery request so the verification boundary is visible, while a deployed service would inject it from its own secret configuration.

## Files I reach for

- `src/appointment_recovery_service.ts` is the application-shaped HTTP entry point.
- `src/run_recovery.ts` runs the same workflow as an operator script.
- `src/appointment_policy.ts` owns the patient-safe state transition and signature check.
- `src/infrai_client.ts` contains the two authenticated REST calls made with the same key.

## License

MIT

## Setting up for real use: Clinic Appointment Event Replay

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Clinic Appointment Event Replay.

**Account & key**

**Clinic Appointment Event Replay:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Clinic Appointment Event Replay: Scheduled / background work**
- **Clinic Appointment Event Replay:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Clinic Appointment Event Replay:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
