# Dominion proposal: independent contexts and reactive delivery

**For design review.** Give each bounded context its own runtime. A domain supplies the classes people extend. An aggregate composes behavior around a root model. The owner of a fact decides whether to publish it. Each receiving context decides what that fact means locally.

The example throughout is a customer redeeming 400 cents on a card with 1,500 cents. GiftCards commits a balance of 1,100. Ledger can record the redemption later, even when the two services run in different processes. This follows the [original vision](vision.md) and the [GiftCard and Ledger stories](pdd/002-user-stories.md). The TypeScript below sketches the proposed client API. [Foundation PR #1](https://github.com/rmolinamir/dominion/pull/1) is the implementation baseline under review.

## Layer 1 · Who owns what?

| Component | Decision it owns |
| --- | --- |
| Domain | The vocabulary: models, commands, queries, facts, rules, and the handlers that give them meaning. |
| Bounded context | Which domains and aggregates work together, which facts other services may consume, and which incoming facts have local meaning. |
| Execution | One command's validation, authorization, transaction, aggregate state, rules, outcome, and staged facts. Reads use an explicit read path. |
| Messaging | Reliable handoff across time. The source owns publication. Each receiver owns its subscriptions and delivery policy. |
| Host and adapters | The process, entry points, external clients, storage, dependency wiring, and lifecycle. |
| Inspection and tracing | The declared relationships available before deployment and the history of a particular execution after it runs. |

A domain is a source of vocabulary. A bounded context is the unit of composition and deployment independence. A host may run two contexts in one process. Each still has its own registry, transactions, and runtime. A domain import grants access to definitions. It grants no access to another service's database or configured commands.

## Layer 2 · What belongs inside each component?

| Component | Constituent parts | Boundary crossed by a caller |
| --- | --- | --- |
| Domain | Root and child models, aggregate and child behavior, command/event classes, handlers, specifications, invariants, typed failures, queries and domain services | A handler receives the model type it operates on. The aggregate owns the write. |
| Bounded context | Named aggregate exports, receiving handlers, public message contracts, private domain definitions | A host creates a runtime from one context. External consumers import a versioned contract. |
| Execution | Command executor, field validation, verified caller context, repository port, transaction runner, event recorder, results | Immediate calls use a configured aggregate's command. An application service can orchestrate a use case. |
| Messaging | Contract serialization, publisher and relay, receive endpoint, consumer dispatch, inbox/outbox, retry and error handling | A committed fact can reach many independent subscribers. A deferred command has a single logical owner. |
| Host and adapters | HTTP/RPC/CLI/worker/trigger entry points, DI registry, database and transport adapters, startup and shutdown | Each host maps its protocol into a command or query. The adapter implements its infrastructure contract. |
| Inspection and tracing | Definition graph, stable external IDs, message lineage, traces, logs and metrics | Tooling can inspect definitions without starting a server. Operators can follow a committed redemption across services. |

This places reads, application services, and domain services in the design without requiring a query bus or a separate read store. An AI tool, if used, is another host or external provider. Its output passes through the same input and authorization boundary. [Application services](pdd/005-application-services.md) · [Repositories](pdd/006-repositories.md) · [Observability](pdd/008-observability.md) · [AI integrations](pdd/009-ai-integrations.md)

## Layer 3 · How the client API fits together

### Author a domain in ordinary TypeScript

~~~ts
// gift-cards/domain.ts
export const { Model, Command, Event, CommandHandler, Aggregate, Invariant } =
  defineDomain('GiftCards')

// gift-cards/model.ts — imports Model from ./domain
export class RedemptionModel extends Model {
  @Id(Identifier) readonly id: string
  @Field(PositiveAmount) readonly amountMinor: number

  constructor(id: string, amountMinor: number) {
    super()
    this.id = id
    this.amountMinor = amountMinor
  }
}

export class GiftCardModel extends Model {
  @Id(Identifier) readonly id!: string
  @Field(MinorUnits) balanceMinor!: number
  @Children(() => RedemptionModel) readonly redemptions: RedemptionModel[] = []
}

// gift-cards/redeem-card.ts
export class RedeemCard extends Command {
  @Field(Identifier) cardId!: string
  @Field(Identifier) redemptionId!: string
  @Field(PositiveAmount) amountMinor!: number
}

export class CardRedeemed extends Event {
  @Field(Identifier) cardId!: string
  @Field(Identifier) redemptionId!: string
  @Field(PositiveAmount) amountMinor!: number
}
~~~

`Identifier`, `MinorUnits`, and `PositiveAmount` are application-owned Standard Schema validators, for example a nonempty string, a safe integer, and a positive safe integer. Decorators attach metadata to real fields. A handler can assign to `card.balanceMinor` normally. Type checking should reject a validator whose output cannot inhabit the declared field. Both namespace imports and destructuring work. Domain definitions reference constructors, and the graph displays class names. Only durable storage and external contracts need names that survive class renaming. [Standard Schema specification](https://standardschema.dev/schema)

At a boundary Dominion awaits validation and uses the parsed output. Field metadata identifies the persisted members and child collections. Hydration must produce actual model instances, including children. For constructors requiring arguments, the model or its repository supplies an explicit factory from validated data. A zero-argument model can receive validated fields after construction. Persisted field validators must accept their own stored output without changing its meaning on each save. A representation-changing conversion belongs in the persistence adapter. A release gate is compiling decorated models with the supported TypeScript settings, including consumption from a Nest host. [TypeScript decorator modes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html#differences-with-experimental-legacy-decorators)

### Put behavior in its own file and compose it at the root

~~~ts
export class RedeemCardHandler extends CommandHandler(RedeemCard, GiftCardModel) {
  target(command: RedeemCard) {
    return command.cardId
  }

  handle(command: RedeemCard, card: GiftCardModel, events: EventRecorder) {
    card.balanceMinor -= command.amountMinor
    card.redemptions.push(new RedemptionModel(command.redemptionId, command.amountMinor))
    events.append(CardRedeemed, {
      cardId: card.id,
      redemptionId: command.redemptionId,
      amountMinor: command.amountMinor,
    })
    return { balanceMinor: card.balanceMinor }
  }
}

export class GiftCard extends Aggregate(GiftCardModel, {
  repository: GiftCardRepository,
  commands: { issue: IssueCardHandler, redeem: RedeemCardHandler },
  invariants: [RedemptionIdIsUnused, RedemptionMustBeCovered, BalanceMustBeNonNegative],
}) {}
~~~

A new operation can live beside its tests and import the model without importing the aggregate. This is the useful part of trait-style composition. For behavior owned by a child, compose its handlers on the child and expose them through the root. A child command identifies both root and child. The executor loads one root, finds the child by its declared identity, and stages their changes together. A missing child yields a typed missing-target result. Every fact carries the root's identity.

The recorder example deliberately accepts an event class and its typed payload. It snapshots the payload at the point the fact occurred. This avoids requiring an inherited constructor to assign data before subclass field initializers run. Event data stays explicit and domain-owned.

### Give each rule a name, a trigger, and a typed failure

~~~ts
class CanCoverRedemption implements Specification<GiftCardModel> {
  constructor(private readonly amountMinor: number) {}

  isSatisfiedBy(card: GiftCardModel) {
    return card.balanceMinor >= this.amountMinor
  }
}

export class RedemptionMustBeCovered extends Invariant(GiftCardModel, {
  when: RedeemCard,
}) {
  check(card: GiftCardModel, command: RedeemCard) {
    if (!new CanCoverRedemption(command.amountMinor).isSatisfiedBy(card)) {
      return new InsufficientBalance({ availableMinor: card.balanceMinor })
    }
  }
}
~~~

A specification answers a business question about a candidate. An invariant enforces a rule at a particular point. Every invariant uses the same convention: return normally on success or return a typed reason. The reason supplies its stable code. A request for 1,200 cents after the first redemption is an expected refusal. A handler leaving a negative balance is an invariant violation. [Evans and Fowler, *Specifications*](https://martinfowler.com/apsupp/spec.pdf) · [Original rule timing](pdd/002-user-stories.md#invariants)

| Declaration | Point of evaluation |
| --- | --- |
| `when: RedeemCard` | After load and before the matching handler. The duplicate-redemption rule also runs here, so a repeated business ID cannot debit the card twice. |
| `when: CardRedeemed` | Against the event and the state at the point it was recorded. Capture that state if validation runs later. An event-specific failure aborts the entire write. |
| No trigger | After a successful handler, including a child handler, before saving the root. |

The executor validates input, opens the transaction, loads or creates the root, runs the applicable rules and handler, validates state and staged events, then saves against the loaded revision. A creation handler explicitly declares create-only behavior and returns the initial model. The adapter performs a unique insert. An existing ID produces `ALREADY_EXISTS`. Updating missing state and creating it are different operations. A separately declared create-if-missing policy must handle an insert race. TypeScript parameter optionality is insufficient to select a policy at runtime.

On success the caller gets the value and committed facts. Expected failures carry a category and a domain or framework code: invalid input, missing target, refusal, violation, or conflict. Storage corruption and adapter outages go to the host's operational error path. On any failed write, abandon the staged model and facts. A returned event is useful to the caller even when messaging is disabled.

### Compose one context per runtime

~~~ts
// @example/gift-card-contracts — published independently
export const cardRedeemedV1 = defineEventContract('gift-cards.card-redeemed.v1', CardRedeemed)

// gift-cards/context.ts
import { cardRedeemedV1 } from '@example/gift-card-contracts'

export const giftCardContext = defineContext({
  aggregates: { GiftCard },
  publishes: [cardRedeemedV1],
})

// ledger/on-card-redeemed.ts
import { cardRedeemedV1, type CardRedeemed } from '@example/gift-card-contracts'
import { EventHandler } from './domain'

export class OnCardRedeemed extends EventHandler(cardRedeemedV1, RecordRedemption) {
  map(event: CardRedeemed) {
    return {
      ledgerId: event.cardId,
      redemptionId: event.redemptionId,
      amountMinor: event.amountMinor,
    }
  }
}

export const ledgerContext = defineContext({
  aggregates: { Ledger },
  eventHandlers: [OnCardRedeemed],
})
~~~

For this story Ledger keeps one ledger per gift card and derives its own ID from the public card ID. Its local command can create the ledger on first entry and enforce a unique redemption ID. This is a Ledger policy. A different ledger model can choose a different target without changing GiftCards. The example contracts package distributes the public payload definition and its wire identifier independently of the producer runtime. On the wire, match that identifier and validate the payload, since two processes cannot share constructor identity.

A context may compose artifacts from multiple domains. Its entry points determine membership. Walk constructor references from those entries to find aggregate models, handlers, child relationships, triggers, repositories, and message contracts. Inheritance alone cannot enumerate JavaScript subclasses. An unreferenced artifact needs an explicit catalog entry to appear in tooling. A separate integration event can be introduced when the public payload needs to evolve independently. This example explicitly exports one domain fact. [Domain and integration events](pdd/003-core-concepts.md#domain-events-vs-integration-events)

### Configure the host and its repository once

~~~ts
// GiftCards process
function createGiftCardRuntime(
  transactions: TransactionRunner,
  repository: GiftCardRepository,
  messaging: MessagingAdapter,
) {
  return createDominion({ context: giftCardContext, transactions, messaging })
    .provide(GiftCardRepository, repository)
}

// Nest module provider
const giftCardProvider = {
  provide: GIFT_CARD_RUNTIME,
  inject: [PgTransactions, PostgresGiftCardRepository, GiftCardMessaging],
  useFactory: createGiftCardRuntime,
}

@Controller('gift-cards')
export class GiftCardController {
  constructor(
    @Inject(GIFT_CARD_RUNTIME)
    private readonly runtime: ReturnType<typeof createGiftCardRuntime>,
  ) {}

  @Post(':cardId/redemptions')
  async redeem(
    @Param('cardId') cardId: string,
    @Body() body: RedeemBody,
    @CurrentActor() actor: Actor,
  ) {
    const { GiftCard } = this.runtime.aggregates
    const result = await GiftCard.commands.redeem.execute({
      cardId, redemptionId: body.redemptionId, amountMinor: body.amountMinor,
    }, { context: { actor } })
    return toHttpResponse(result)
  }
}
~~~

The controller, actor decorator, provider token and HTTP mapping belong to the host. A Fastify route, RPC procedure or CLI uses the same configured command. An application service earns its place when it coordinates work, chooses immediate or deferred execution, or shapes a business use case. Nest constructs and disposes its clients. The Dominion registry maps typed ports to supplied instances within one runtime. Command execution establishes an async scope for the current transaction, caller, and scoped lookups. The domain authorizes the business operation using verified caller information. A queue envelope propagates causality and explicitly permitted identity data. HTTP credentials stay at the host. [Host examples](pdd/005-application-services.md) · [Dependency registry](pdd/007-infrastructure.md) · [Nest custom providers](https://docs.nestjs.com/fundamentals/custom-providers)

The root declares which repository port owns its state. The executor resolves its adapter and passes the active transaction through to its load, insert, or revision-checked save. For a read or an application service, the host enters through the owning runtime before calling any scoped hook:

~~~ts
// A host has authenticated the actor and verified their tenant.
return giftCards.withContext({ actor, tenantId }, () => getGiftCardBalance(cardId))

async function getGiftCardBalance(cardId: string) {
  const { actor, tenantId } = useContext()
  const cards = useRepository(GiftCardReadRepository)
  return cards.balanceVisibleTo(cardId, actor, tenantId)
}
~~~

`runtime.withContext(seed, work)` selects that runtime’s registry and establishes the verified caller for the duration of the callback, including its awaited work. It opens no write transaction. On return or error the runtime closes that scope and restores the enclosing one. A scoped hook called outside a live scope fails explicitly. A command executed on the same runtime inside the callback inherits the caller, opens its own write transaction and restores the read scope on completion. A second runtime requires its own entry and caller seed. Detailed query declaration syntax remains open. A read can use the same database as the write model.

### Run reactive delivery from the receiving context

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

### Keep delivery correct across crashes

1. GiftCards saves the aggregate revision and the outbox row in the **same transaction**. A committed outbox entry includes a stable message ID. The relay may publish it more than once.
2. Ledger validates the versioned payload, maps it to the local command, and executes it with delivery metadata. The executor atomically commits the inbox receipt, the Ledger write and any new outbox entries. The receipt key includes both subscription identity and message ID. This must participate in the command's own unit of work. An outer transaction invoking an independently committing nested command would break atomicity.
3. Acknowledge after commit. After a crash between commit and acknowledgement, the receipt suppresses repeated processing. A separate message with the same business redemption ID also cannot create a second ledger entry. A business refusal gets a durable terminal outcome. A malformed contract goes to quarantine. A transient outage retries with a limit and an inspectable error destination.
4. No cross-context ordering guarantee is assumed. This story uses independent redemption IDs. A workflow requiring ordering must define the ordering key, sequence handling, and replay behavior for its chosen transport. Irreversible third-party effects require their own idempotency strategy.

[MassTransit transactional outbox](https://masstransit.massient.com/concepts/outbox) · [SQS delivery semantics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)

### Inspect definitions and follow a real execution

A static graph can show `GiftCard → RedeemCardHandler → RedeemCard`, the trigger for `RedemptionMustBeCovered`, and `CardRedeemed → OnCardRedeemed → RecordRedemption`. The publication declaration says which facts *may* leave GiftCards. The event recorder tells us which facts a particular invocation actually raised. Tools can join independently exported context catalogs by wire contract without constructing a shared runtime.

Carry message identity, root identity, correlation and causation IDs across the handoff. Propagate trace context alongside them. Capture command, transaction, consumer and retry outcomes through host-supplied sinks. A trace should answer whether the card write committed, whether the relay published, and which Ledger attempt committed. [Original observability design](pdd/008-observability.md) · [W3C Trace Context](https://www.w3.org/TR/trace-context/)

## Layer 4 · Review and delivery sequence

| Reviewable increment | Evidence that it works |
| --- | --- |
| Definitions and one write | Issue a card with 1,500 cents, reject a duplicate issue, redeem 400, then refuse 1,200. Exercise child routing, an event-time rule, invalid input and an optimistic concurrency race. Each failure leaves state and pending events consistent. |
| Read scope | Interleave balance queries on two runtimes that bind the same read port to different repositories. Use different verified callers. Each query must see its own caller, tenant and repository across an await. Assert zero write transactions and no scope leakage after success or failure. |
| Two local contexts | Start two isolated registries and a shared in-memory transport. Redeem via the host and drain delivery. The card contains one redemption and Ledger records one entry. Add another listener without changing either existing service. |
| Durable adapter | Stop GiftCards after commit and before publication. Restart its relay. Stop Ledger after commit and before acknowledgement. Restart its worker. Assert one debit and one ledger entry. Deliver two distinct redemptions before their ledger exists. After an insert race, reload and apply the losing delivery or roll back its inbox receipt for retry. Assert both redemption IDs appear exactly once. |
| Deployment and inspection | Run the API and Ledger worker separately with only their own repositories. Exercise a version mismatch, exhausted retries, and a subscription rename with a pinned endpoint ID. Verify an operator can connect both writes through the message lineage. |

Exercise three additional recovery windows with Ledger configured to publish `RedemptionRecorded`:

- Deliver the same message concurrently to two workers before the ledger exists. Assert one committed receipt, one ledger entry and one outgoing fact.
- Crash the relay after broker acceptance and before it marks the outbox row sent. On restart it must reuse the message ID. Assert one ledger entry and one outgoing fact across both deliveries.
- Fail the consumer after staging its receipt and before committing its write. The attempt must roll back the receipt, write and outgoing fact together. Redelivery must commit all three.

For hydration, load a persisted redemption child whose constructor requires arguments. Verify its class identity and field values after hydration and a second save/load cycle.

**Relationship to PR #1.** Its portable definitions and Node executor already demonstrate Standard Schema validation, one write with an expected revision, buffered events, rollback, and async hooks for providers, transactions, and logging. Its memory store and tests are useful acceptance fixtures. The proposed class fields, context-owned client, creation insert, scoped repository API, timed specifications, stable public contracts, receiver-owned reactions, and durable delivery are additional design work. PR #1 returns flat errors and has a generic store. This proposal calls for categorized outcomes and a domain repository port over a transaction-aware adapter. Keep a single persistence path so a command cannot save through both abstractions. [PR #1 implementation at the reviewed revision](https://github.com/rmolinamir/dominion/tree/f01287cd4c8dcd545be1291041a291035659596c/packages)

**Decisions for review.** Approve the independent context as the runtime boundary, the decorated class as the field declaration, and receiver-owned mapping to a local command as the first reactive slice. Before implementation, prototype the decorator/hydration contract and the atomic inbox-to-command transaction. Both affect observable client behavior. Broker provisioning helpers, replay tooling, advanced query syntax, and graph rendering can follow evidence from the first two services.
