# Proposal: transport adapters for reactive delivery

This follow-up to the [client API](context-owned-dominion.md) sketches deployment choices and failure handling for the GiftCards → Ledger story. The portable API exposes a versioned fact and one receiving handler. This proposal concerns the code that fulfils that port in production. The AWS configuration is illustrative.

## Run reactive delivery from the receiving context

The host chooses the adapter at boot. Here are the proposed AWS settings for the two deployments. Each receives credentials and a database adapter from its own host.

~~~ts
// GiftCards deployment
const giftCardMessaging = amazonSnsSqs({
  sns: giftCardSns,
  outbox: giftCardOutbox,
})

// Ledger deployment
const ledgerMessaging = amazonSnsSqs({
  sqs: ledgerSqs,
  sns: ledgerSns,
  inbox: ledgerInbox,
  outbox: ledgerOutbox,
  endpoints: [{ handler: OnCardRedeemed, queue: 'ledger-record-redemption' }],
})
~~~

The endpoint override pins a physical queue identity. The event and target command still come from the handler declaration. Both hosts can read the same versioned public contract from a separately published contract module. Keeping the identifier and payload schema together in that module lets the producer reference the same descriptor in its publication declaration.

~~~ts
// Ledger process, with its own configuration and clients
const ledger = createDominion({
  context: ledgerContext,
  transactions: ledgerTransactions,
  messaging: ledgerMessaging,
}).provide(LedgerRepository, ledgerRepository)

await ledger.messaging.start()
~~~

Registration of `OnCardRedeemed` gives Ledger its subscription. The transport adapter derives a receive endpoint from local registrations, with deployment overrides for a durable subscription name, concurrency, retries, and error destination. A class rename must preserve an existing subscription's configured identity. Each distinct subscriber gets its own delivery. Replicas of that subscriber share a queue. A consumer can also have a dedicated endpoint where isolation or throughput requires it. The origin keeps no list of receivers. This follows MassTransit's consumer registration and endpoint conventions and the PDD's publisher/subscriber ports. [MassTransit consumers](https://masstransit.massient.com/configuration/consumers) · [Original transport adapters](pdd/007-infrastructure.md#transport-adapters)

The event already crossed a process boundary. By default, mapping a delivery to `RecordRedemption` executes that command locally in Ledger. An application service can instead send a command for deferred execution when it needs an independent queue or schedule. Send has one logical destination and returns an acceptance receipt. Execute returns the business outcome. An HTTP host that promises deferred work responds with acceptance only after durable handoff. Pub/sub delivery concerns stay outside the portable definition layer.

| Deployment | What starts and what it guarantees |
| --- | --- |
| Local | Two context runtimes share one in-memory transport. Start Ledger’s listener before redeeming. Await a transport drain in tests. Work in memory lasts for the process lifetime. |
| Durable workers | GiftCards writes an outbox entry in its database transaction. Its host starts a relay or deploys one separately. On AWS the relay publishes to SNS. The Ledger deployment owns its SQS queue and subscription, workers, and error queue. RabbitMQ or another adapter can implement the same delivery contract. |
| Cloud trigger | The cloud owns polling. A Ledger function passes its batch to the receive adapter and awaits per-record outcomes. For Lambda/SQS enable partial batch responses to retry only failed records. A trigger does not implicitly run an outbound relay. |

Provision durable subscriptions before the first event that must reach them. Adding a new consumer receives future events. Backfilling earlier history requires a separate replay source and policy. The host owns start, shutdown and draining in each topology. [SNS/SQS receive endpoints](https://masstransit.massient.com/configuration/transports/amazon-sqs) · [Lambda batch failures](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)

## Keep delivery correct across crashes

1. GiftCards saves the aggregate revision and the outbox row in the **same transaction**. A committed outbox entry includes a stable message ID. The relay may publish it more than once.
2. Ledger validates the versioned payload, maps it to the local command, and executes it with delivery metadata. The executor atomically commits the inbox receipt, the Ledger write and any new outbox entries. The receipt key includes both subscription identity and message ID. This must participate in the command's own unit of work. An outer transaction invoking an independently committing nested command would break atomicity.
3. Acknowledge after commit. After a crash between commit and acknowledgement, the receipt suppresses repeated processing. A separate message with the same business redemption ID also cannot create a second ledger entry. A business refusal gets a durable terminal outcome. A malformed contract goes to quarantine. A transient outage retries with a limit and an inspectable error destination.
4. No cross-context ordering guarantee is assumed. This story uses independent redemption IDs. A workflow requiring ordering must define the ordering key, sequence handling, and replay behavior for its chosen transport. Irreversible third-party effects require their own idempotency strategy.

[MassTransit transactional outbox](https://masstransit.massient.com/concepts/outbox) · [SQS delivery semantics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)

## Prototype acceptance cases

Exercise three additional recovery windows with Ledger configured to publish `RedemptionRecorded`:

- Deliver the same message concurrently to two workers before the ledger exists. Assert one committed receipt, one ledger entry and one outgoing fact.
- Crash the relay after broker acceptance and before it marks the outbox row sent. On restart it must reuse the message ID. Assert one ledger entry and one outgoing fact across both deliveries.
- Fail the consumer after staging its receipt and before committing its write. The attempt must roll back the receipt, write and outgoing fact together. Redelivery must commit all three.

Deliver two distinct redemptions concurrently to an empty ledger. After an insert race, reload and apply the losing delivery or leave it eligible for retry. Both IDs must appear exactly once. Provision an endpoint under a pinned subscription ID and verify that a class rename preserves its queue and inbox history.
