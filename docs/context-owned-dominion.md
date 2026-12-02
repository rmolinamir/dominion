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
// gift-cards/fields.ts
import { z } from 'zod'

export const Identifier = z.string().min(1)
export const MinorUnits = z.int()
export const PositiveAmount = MinorUnits.positive()

// gift-cards/domain.ts — safe to import from the public contracts module
export const { Model, Command, Event, CommandHandler, Aggregate, Invariant, Specification, Query, QueryHandler } =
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
  @Target(Identifier) cardId!: string
  @Field(Identifier) redemptionId!: string
  @Field(PositiveAmount) amountMinor!: number
}

// Public fact, exported from @example/gift-card-contracts
export class CardRedeemed extends Event {
  @Source(Identifier) cardId!: string
  @Field(Identifier) redemptionId!: string
  @Field(PositiveAmount) amountMinor!: number
}
~~~

`Identifier`, `MinorUnits`, and `PositiveAmount` are application-owned Standard Schema validators, for example a nonempty string, a safe integer, and a positive safe integer. Decorators attach metadata to real fields. A handler can assign to `card.balanceMinor` normally. Type checking should reject a validator whose output cannot inhabit the declared field. Both namespace imports and destructuring work. Domain definitions reference constructors, and the graph displays class names. Only durable storage and external contracts need names that survive class renaming. [Standard Schema specification](https://standardschema.dev/schema)

At a boundary Dominion awaits validation and uses the parsed output. Field metadata identifies the persisted members and child collections. Hydration must produce actual model instances, including children. For constructors requiring arguments, the model or its repository supplies an explicit factory from validated data. A zero-argument model can receive validated fields after construction. Persisted field validators must accept their own stored output without changing its meaning on each save. A representation-changing conversion belongs in the persistence adapter. A release gate is compiling decorated models with the supported TypeScript settings, including consumption from a Nest host. [TypeScript decorator modes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html#differences-with-experimental-legacy-decorators)

### Put behavior in its own file and compose it at the root

~~~ts
export class RedeemCardHandler extends CommandHandler(RedeemCard, GiftCardModel) {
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

`@Target(Identifier)` validates the command field and marks the root ID to load. The aggregate composition supplies the root type. The redemption ID identifies the child being created and stays an ordinary validated field. A command addressing an existing child declares a child selector in addition to its root target. On a fact, `@Source(Identifier)` marks the originating root ID. The recorder checks it against the executing root. Subscribers use the versioned event contract for routing and choose their own local target. Neither decorator requires importing the aggregate class.

A new operation can live beside its tests and import the model without importing the aggregate. This is the useful part of trait-style composition. For behavior owned by a child, compose its handlers on the child and expose them through the root. A child command identifies both root and child. The executor loads one root, finds the child by its declared identity, and stages their changes together. A missing child yields a typed missing-target result. Every fact carries the root's identity.

The recorder example deliberately accepts an event class and its typed payload. It snapshots the payload at the point the fact occurred. This avoids requiring an inherited constructor to assign data before subclass field initializers run. Event data stays explicit and domain-owned.

### Give each rule a name, a trigger, and a typed failure

~~~ts
class CanCoverRedemption extends Specification(GiftCardModel) {
  constructor(private readonly amountMinor: number) { super() }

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

The model constructor is a value in both `Specification(GiftCardModel)` and `Invariant(GiftCardModel, …)`. It identifies the candidate model for typing and inspection. A specification answers a business question about a candidate. An invariant enforces a rule at a particular point. Every invariant uses the same convention: return normally on success or return a typed reason. The reason supplies its stable code. A request for 1,200 cents after the first redemption is an expected refusal. A handler leaving a negative balance is an invariant violation. [Evans and Fowler, *Specifications*](https://martinfowler.com/apsupp/spec.pdf) · [Original rule timing](pdd/002-user-stories.md#invariants)

| Declaration | Point of evaluation |
| --- | --- |
| `when: RedeemCard` | After load and before the matching handler. The duplicate-redemption rule also runs here, so a repeated business ID cannot debit the card twice. |
| `when: CardRedeemed` | Against the event and the state at the point it was recorded. Capture that state if validation runs later. An event-specific failure aborts the entire write. |
| No trigger | After a successful handler, including a child handler, before saving the root. |

The executor validates input, opens the transaction, loads or creates the root, runs the applicable rules and handler, validates state and staged events, then saves against the loaded revision. A creation handler explicitly declares create-only behavior and returns the initial model. The adapter performs a unique insert. An existing ID produces `ALREADY_EXISTS`. Updating missing state and creating it are different operations. A separately declared create-if-missing policy must handle an insert race. TypeScript parameter optionality is insufficient to select a policy at runtime.

On success the caller gets the value and committed facts. Expected failures carry a category and a domain or framework code: invalid input, missing target, refusal, violation, or conflict. Storage corruption and adapter outages go to the host's operational error path. On any failed write, abandon the staged model and facts. A returned event is useful to the caller even when messaging is disabled.

### Compose one context per runtime

~~~ts
// @example/gift-card-contracts/index.ts — the producer owns this package
import { CardRedeemed } from './card-redeemed'
export { CardRedeemed }
export const cardRedeemedV1 = defineEventContract('gift-cards.card-redeemed.v1', CardRedeemed)

// gift-cards/context.ts
import { cardRedeemedV1 } from '@example/gift-card-contracts'

export const giftCardContext = defineContext({
  aggregates: { GiftCard },
  caller: GiftCardCaller,
  queries: { balance: GetGiftCardBalanceHandler },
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

The public package contains the decorated event class, its field validators and the versioned descriptor. It can load without the GiftCards service, repository or messaging client. The descriptor pairs a wire name with the validator derived from the event class. For a 400-cent redemption its application envelope contains, for example:

~~~json
{
  "type": "gift-cards.card-redeemed.v1",
  "messageId": "msg-7",
  "data": { "cardId": "card-1", "redemptionId": "redemption-7", "amountMinor": 400 }
}
~~~

Ledger matches the wire name, validates the payload with the descriptor it imported, then invokes the registered mapping. The resulting local input has `ledgerId: 'card-1'`. An incompatible payload change gets a new version so deployments can migrate independently.

For this story Ledger keeps one ledger per gift card and derives its own ID from the public card ID. Its local command can create the ledger on first entry and enforce a unique redemption ID. This is a Ledger policy. A different ledger model can choose a different target without changing GiftCards. The example contracts package distributes the public payload definition and its wire identifier independently of the producer runtime. On the wire, match that identifier and validate the payload, since two processes cannot share constructor identity.

The Ledger side of the slice uses its own domain classes. Assume its create-if-missing handler policy supplies an empty ledger model when loading a new target. The executor still owns the uniqueness guard and the write transaction.

~~~ts
// ledger/record-redemption.ts
export class RecordRedemption extends Command {
  @Target(Identifier) ledgerId!: string
  @Field(Identifier) redemptionId!: string
  @Field(PositiveAmount) amountMinor!: number
}

export class RecordRedemptionHandler extends CommandHandler(RecordRedemption, LedgerModel) {
  handle(command: RecordRedemption, ledger: LedgerModel, events: EventRecorder) {
    if (ledger.entries.some(entry => entry.id === command.redemptionId)) return
    ledger.entries.push({ id: command.redemptionId, amountMinor: command.amountMinor })
    events.append(RedemptionRecorded, {
      ledgerId: command.ledgerId, redemptionId: command.redemptionId,
    })
  }
}
~~~

`Ledger` registers this handler as `commands.recordRedemption`. A second delivery of the same redemption produces a single entry and a single resulting fact. The receiver owns the meaning of its local command even when its target happens to equal the source card ID.

A context may compose artifacts from multiple domains. Its entry points determine membership. Walk constructor references from those entries to find aggregate models, handlers, child relationships, triggers, repositories, and message contracts. Inheritance alone cannot enumerate JavaScript subclasses. An unreferenced artifact needs an explicit catalog entry to appear in tooling. A separate integration event can be introduced when the public payload needs to evolve independently. This example explicitly exports one domain fact. [Domain and integration events](pdd/003-core-concepts.md#domain-events-vs-integration-events)

### Configure the host and its repository once

~~~ts
// GiftCards process
function createGiftCards(
  transactions: TransactionRunner,
  repository: GiftCardRepository,
  reads: GiftCardReadRepository,
  messaging: MessagingAdapter,
) {
  return createDominion({ context: giftCardContext, transactions, messaging })
    .provide(GiftCardRepository, repository)
    .provide(GiftCardReadRepository, reads)
}

// Nest module provider
const giftCardProvider = {
  provide: GIFT_CARDS,
  inject: [PgTransactions, PostgresGiftCardRepository, PgGiftCardReads, GiftCardMessaging],
  useFactory: createGiftCards,
}

@Controller('gift-cards')
export class GiftCardController {
  constructor(
    @Inject(GIFT_CARDS)
    private readonly giftCards: ReturnType<typeof createGiftCards>,
  ) {}

  @Post(':cardId/redemptions')
  async redeem(
    @Param('cardId') cardId: string,
    @Body() body: RedeemBody,
    @VerifiedCaller() caller: GiftCardCaller,
  ) {
    const { GiftCard } = this.giftCards.aggregates
    const result = await GiftCard.commands.redeem.execute({
      cardId, redemptionId: body.redemptionId, amountMinor: body.amountMinor,
    }, { context: caller })
    return toHttpResponse(result)
  }
}
~~~

The controller, actor decorator, provider token and HTTP mapping belong to the host. A Fastify route, RPC procedure or CLI uses the same configured command. An application service earns its place when it coordinates work, chooses immediate or deferred execution, or shapes a business use case. Nest constructs and disposes its clients. The Dominion registry maps typed ports to supplied instances within one runtime. Command execution establishes an async scope for the current transaction, caller, and scoped lookups. The domain authorizes the business operation using verified caller information. A queue envelope propagates causality and explicitly permitted identity data. HTTP credentials stay at the host. [Host examples](pdd/005-application-services.md) · [Dependency registry](pdd/007-infrastructure.md) · [Nest custom providers](https://docs.nestjs.com/fundamentals/custom-providers)

The root declares which repository port owns its state. The executor resolves its adapter and passes the active transaction through to its load, insert, or revision-checked save. The read port is a boot-time binding too.

### Read the resulting balance

~~~ts
// gift-cards/caller.ts — shared by the context definition and its handlers
export const GiftCardCaller = z.object({
  actorId: Identifier,
  tenantId: Identifier,
})
export type GiftCardCaller = z.output<typeof GiftCardCaller>

// gift-cards/balance.ts
export abstract class GiftCardReadRepository {
  abstract balanceVisibleTo(cardId: string, caller: GiftCardCaller): Promise<number>
}

export class GetGiftCardBalance extends Query {
  @Field(Identifier) cardId!: string
}

export class GetGiftCardBalanceHandler extends QueryHandler(GetGiftCardBalance) {
  async handle(query: GetGiftCardBalance) {
    const caller = useContext(GiftCardCaller)
    const cards = useRepository(GiftCardReadRepository)
    const balanceMinor = await cards.balanceVisibleTo(query.cardId, caller)
    return { balanceMinor }
  }
}

// Inside the host, after authentication and tenant verification
const balance = await giftCards.queries.balance.execute({ cardId: 'card-1' }, {
  context: { actorId: 'clerk-1', tenantId: 'store-1' },
})
~~~

`Query` and `QueryHandler` come from the GiftCards domain. The configured query's `execute` method establishes the execution scope in the GiftCards process and awaits the handler. It selects the owning registry and validates the host-supplied caller against the context's caller schema. Parsing checks shape; the host authenticates the identity. `useContext(GiftCardCaller)` requires that same registered schema and returns its inferred output type. Both hooks synchronously look up values already present in the active scope. The repository method performs asynchronous I/O.

The scope stays live across awaited work and closes on completion or error. A hook outside that scope fails. A nested command on the same context can inherit the verified caller and opens its own write transaction. A different context requires an explicit entry and caller. The balance query opens no write transaction. The earlier draft exposed scope setup as a public `withContext` callback; the configured operation now handles it. Application services call these configured operations or receive their dependencies explicitly.

### Run the reaction through the messaging port

GiftCards declares the events it publishes. Ledger registers each receiving handler once. Starting Ledger's configured messaging port attaches those subscriptions. A committed redemption causes the listener to run automatically. A controller only awaits the business outcome of the debit.

~~~ts
// Ledger process
const ledger = createDominion({
  context: ledgerContext,
  transactions: ledgerTransactions,
  messaging: ledgerMessaging,
}).provide(LedgerRepository, ledgerRepository)

await ledger.messaging.start()
~~~

A publication fans out to independent subscribers. Replicas of one subscriber share its work. For this reaction the incoming fact maps directly to a Ledger command that executes locally. The port acknowledges success after the local outcome commits. A durable implementation must survive redelivery without a second ledger entry. Stable message identity and causation connect the two writes. Choosing deferred command delivery instead gives the sender an acceptance receipt for one logical destination. The host owns startup and shutdown.

The client-facing convention follows MassTransit: register the consumer once and derive its subscription from the message it consumes. Transport provisioning, broker settings and crash recovery belong to [the companion transport proposal](https://github.com/rmolinamir/dominion/pull/3). [MassTransit consumers](https://masstransit.massient.com/configuration/consumers) · [Original transport ports](pdd/007-infrastructure.md#transport-adapters)

### Follow one redemption through both contexts

In this acceptance example the GiftCards repository already contains `card-1` with 1,500 cents. The two configured contexts share an in-memory transport. The test keeps a reference to Ledger's repository to inspect the committed outcome.

~~~ts
await ledger.messaging.start()
const caller = { actorId: 'clerk-1', tenantId: 'store-1' }
const options = { context: caller }
const { GiftCard } = giftCards.aggregates

const redeemed = await GiftCard.commands.redeem.execute({
  cardId: 'card-1', redemptionId: 'redemption-7', amountMinor: 400,
}, options)
assert.equal(redeemed.ok, true)

const balance = await giftCards.queries.balance.execute({ cardId: 'card-1' }, options)
assert.deepEqual(balance, { balanceMinor: 1100 })

await transport.drain()
const storedLedger = await ledgerRepository.load('card-1')
assert.deepEqual(storedLedger?.state.entries, [{ id: 'redemption-7', amountMinor: 400 }])
~~~

Here the balance query returns the read handler's value. Draining the local transport waits for Ledger's asynchronous reaction and its commit. GiftCards' HTTP handler can return as soon as the debit commits. If Ledger's listener is down in a durable deployment, the debit still succeeds and Ledger can catch up after restart.

### Inspect definitions and follow a real execution

A static graph can show `GiftCard → RedeemCardHandler → RedeemCard`, the trigger for `RedemptionMustBeCovered`, and `CardRedeemed → OnCardRedeemed → RecordRedemption`. The publication declaration says which facts *may* leave GiftCards. The event recorder tells us which facts a particular invocation actually raised. Tools can join independently exported context catalogs by wire contract without constructing a shared runtime.

Carry message identity, root identity, correlation and causation IDs across the handoff. Propagate trace context alongside them. Capture command, transaction, consumer and retry outcomes through host-supplied sinks. A trace should answer whether the card write committed, whether the relay published, and which Ledger attempt committed. [Original observability design](pdd/008-observability.md) · [W3C Trace Context](https://www.w3.org/TR/trace-context/)

## Layer 4 · Review and delivery sequence

| Reviewable increment | Evidence that it works |
| --- | --- |
| Definitions and one write | Issue a card with 1,500 cents, reject a duplicate issue, redeem 400, then refuse 1,200. Exercise child routing, an event-time rule, invalid input and an optimistic concurrency race. Each failure leaves state and pending events consistent. |
| Read scope | Interleave balance queries on two runtimes that bind the same read port to different repositories. Use different verified callers. Each query must see its own caller, tenant and repository across an await. Assert zero write transactions and no scope leakage after success or failure. |
| Two local contexts | Start two isolated registries and a shared in-memory transport. Redeem via the host and drain delivery. The card contains one redemption and Ledger records one entry. Add another listener without changing either existing service. |

For hydration, load a persisted redemption child whose constructor requires arguments. Verify its class identity and field values after hydration and a second save/load cycle.

**Relationship to PR #1.** Its portable definitions and Node executor already demonstrate Standard Schema validation, one write with an expected revision, buffered events, rollback, and async hooks for providers, transactions, and logging. Its memory store and tests are useful acceptance fixtures. The proposed class fields, context-owned client, creation insert, scoped repository API, timed specifications, stable public contracts, receiver-owned reactions, and durable delivery are additional design work. PR #1 returns flat errors and has a generic store. This proposal calls for categorized outcomes and a domain repository port over a transaction-aware adapter. Keep a single persistence path so a command cannot save through both abstractions. [PR #1 implementation at the reviewed revision](https://github.com/rmolinamir/dominion/tree/f01287cd4c8dcd545be1291041a291035659596c/packages)

**Decisions for review.** Approve the independent context as the runtime boundary, the decorated class as the field declaration, and receiver-owned mapping to a local command as the first reactive slice. Prototype decorated model hydration and the local two-context flow first. Review the transport implementation and its crash guarantees in the separate adapter proposal.
