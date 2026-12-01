# Architecture Rules for Transfer-101

## 1. Scope and priorities

Organize code by feature using Locality of Behavior (LoB). Apply SOLID to responsibilities and dependency boundaries. Prioritize transaction correctness, traceable execution paths, meaningful tests, and simple Go code.

These rules specify the intended architecture for transfer creation and lookup, funds, dispatch, recovery, reconciliation, and the mock bank. Inspect the active branch, schema, and tests to establish the current implementation before proposing changes.

- Use the Go 1.26+ toolchain defined by the project. Prefer the standard library and the existing PostgreSQL driver. Justify any toolchain or dependency change separately.
- Refactor one workflow at a time. Preserve API behavior, database contracts, stored data, and operational commands unless the requested change explicitly covers them.
- Keep related code and tests near their feature. Group files by responsibility within each feature package. Introduce a subpackage when the import boundary or an independent responsibility justifies it.
- Use concrete types for business values, pure rules, and local components. Create shared packages only when a specific responsibility is shared across features.

## 2. Responsibilities and dependency direction

| Component | Owns |
| --- | --- |
| HTTP handler | Authentication context, request decoding, format validation, and mapping application outcomes to HTTP responses. |
| Application service | Business validation, workflow decisions, and coordination through explicit dependencies. |
| Background worker | Scheduling, polling, cancellation, and shutdown. Invoke shared workflows for business decisions and state transitions. |
| PostgreSQL adapter | Queries, row mapping, database error translation, and atomic operations under the appropriate transaction and lock boundaries. |
| Provider adapter | HTTP requests and responses, provider JSON, timeout handling, and translation into application outcomes. |
| Composition root in `cmd` | Configuration and construction of concrete dependencies, services, handlers, and workers. |

Application contracts use business types. HTTP requests, response writers, SQL handles and transactions, and provider wire types belong to their adapters. Validate business invariants in services even when handlers also validate input format.

Within one package, file boundaries rely on review and tests. If compiler-enforced boundaries are warranted, place adapters in subpackages such as `internal/transfer/postgres` or `internal/transfer/providerhttp`. Adapters may import the application contracts they implement. The composition root imports both application and adapter packages. Keep that import direction acyclic.

## 3. Apply SOLID in Go

| Principle | Prefer | Avoid |
| --- | --- | --- |
| Single Responsibility | Let each handler, service, and adapter change for its own reasons. | Mixing JSON decoding, balance mutations, and HTTP response writing in one workflow. |
| Open/Closed | Extend provider or persistence behavior at a real substitution point. Update business rules directly when requirements change. | Plugin registries or strategies for hypothetical integrations. |
| Liskov Substitution | Require real adapters and fakes to honor the same error, cancellation, idempotency, and outcome semantics. | A provider or fake that converts an ambiguous 504 into a definitive rejection. |
| Interface Segregation | Define narrow contracts on the consumer side. Recovery needs inquiry and guarded submission. Report readers need report retrieval. | Making recovery depend on report generation, HTTP lifecycle, or provider methods it never uses. |
| Dependency Inversion | Inject required stores and clients through service constructors. Return concrete service types and wire them explicitly in `cmd`. | Opening a database or creating a provider client inside a service constructor or business method. |

Use constructor parameters for required dependencies. Pass `context.Context` first on I/O operations and keep it scoped to the call. Inject clocks or ID generators when the workflow or a test needs control over them. Describe operations with meaningful contracts such as atomic claim or conditional finalization. Keep multi-table updates within the adapter transaction that owns the atomic operation. Avoid generic CRUD repositories, redundant forwarding interfaces, service locators, mutable globals, and DI frameworks.

## 4. Funds example and PostgreSQL models

### Avoid passing the database into an application operation

```go
funds, err := ReadFunds(ctx, db, merchantID, sourceID)
```

The caller has to supply a SQL connection to run a business operation. This couples the entry point to PostgreSQL and makes the service boundary harder to exercise independently.

### Inject the capability the service needs

The following example shows a read-only slice. Use the repository's existing names and error contracts when implementing it.

```go
type fundsReader interface {
    ReadFunds(ctx context.Context, merchantID, sourceID string) (Funds, error)
}

type FundsService struct {
    store fundsReader
}

func NewFundsService(store fundsReader) *FundsService {
    return &FundsService{store: store}
}

func (s *FundsService) Read(ctx context.Context, merchantID, sourceID string) (Funds, error) {
    return s.store.ReadFunds(ctx, merchantID, sourceID)
}
```

Construct the concrete store from the database handle in `cmd` and pass it to `NewFundsService`. Keep opening-balance initialization, reservation, and settlement behind the contracts of the workflows that own them.

### Map query columns at the adapter boundary

```go
type merchantFundsRow struct {
    MerchantID      string `db:"merchant_id"`
    SourceAccountID string `db:"source_account_id"`
    OpeningAmount   int64  `db:"opening_amount"`
    Available       int64  `db:"available"`
    Held            int64  `db:"held"`
}

func (s *PostgresStore) ReadFunds(ctx context.Context, merchantID, sourceID string) (Funds, error) {
    var row merchantFundsRow
    err := s.db.QueryRowContext(ctx, `
        SELECT merchant_id, source_account_id, opening_amount, available, held
        FROM merchant_funds
        WHERE merchant_id = $1 AND source_account_id = $2`,
        merchantID, sourceID,
    ).Scan(&row.MerchantID, &row.SourceAccountID, &row.OpeningAmount, &row.Available, &row.Held)
    if err != nil {
        return Funds{}, err // Apply the repository's existing error mapping here.
    }
    return Funds{
        MerchantID:      row.MerchantID,
        SourceAccountID: row.SourceAccountID,
        OpeningAmount:   row.OpeningAmount,
        Available:       row.Available,
        Held:            row.Held,
    }, nil
}
```

Row models represent the columns an adapter reads or writes, including nullable fields when relevant. With `database/sql`, the query projection and `Scan` order determine the mapping. The `db` tags in the example document column names. Use explicit column projections and keep row models separate from API and application types. SQL migrations define the database types, defaults, indexes, and constraints.

## 5. Database migrations

Keep dbmate SQL migrations in two streams.

```text
database/
  migrations/
    transfer/    # Application database SQL
    mockbank/    # Mock provider database SQL
```

When relocating existing migrations, preserve their filenames, version numbers, SQL contents, up/down directives, and dbmate history. Apply each stream to its own database. Update all consumers of the moved paths, including Docker build context and images, CI, local commands and scripts, startup checks, and test fixtures. During verification, check a fresh test database and an already-migrated database so dbmate neither misses migrations nor reapplies recorded versions.

## 6. Transfer invariants

### Identity and duplicate requests

- Identify a transfer by `(merchant_id, reference_id)`. Preserve merchant scoping, the database uniqueness constraint, and the original provider reference.
- Repeating the same request returns the stored transfer and does not create another outbound transfer. A different amount, destination account, or bank code under the same identity maps to HTTP `409 Conflict`. Compare using the existing normalization rules and retain leading zeros in account numbers.
- Rely on database constraints for concurrent requests. Reuse of idempotency keys requires an explicit retention policy.

### State, funds, and atomicity

- Preserve the stored states `PENDING`, `PROCESSING`, `SUCCESS`, and `FAILED`. `PENDING` represents work that has not been claimed. `PROCESSING` represents claimed work awaiting a final outcome. `UNKNOWN` can describe uncertainty to callers without adding a persisted state.
- Commit the claim, durable identity, and provider reference before provider I/O. Keep network calls outside database transactions and lock lifetimes.
- Treat a timeout, HTTP 504, lost connection, cancellation, or interrupted claim as ambiguous when the provider might have applied the transfer. Keep the transfer `PROCESSING` with funds held in that case. Use `FAILED` only for a definitive failure under the provider contract or trustworthy evidence that submission did not occur and will not occur.
- Finalize conditionally in a short transaction. Persist the state transition and associated funds effects atomically. Late and duplicate evidence must never overwrite a final outcome or move funds twice. Escalate conflicting evidence for investigation.
- Preserve the existing lock order, lease ownership checks, and concurrency controls. Changes to debit, refund, ledger, or settlement scope require an explicit design decision.

### Retry and reconciliation

- Reuse the stable reference for guarded submission. Require documented provider deduplication guarantees or definitive evidence that another submission is safe. Preserve any applicable lease, retention epoch, and resubmission window checks.
- Prefer provider inquiry where available. Use authoritative reports according to their scope, time coverage, completeness, and settlement rules. Missing entries alone do not prove failure.
- Make report imports safe to repeat. Verify provenance and relevant fields, and handle duplicate files or rows. Keep workers safe under repeated and concurrent execution with bounded retries, backoff, and a path for review when final evidence remains unavailable.

## 7. Errors, resources, and observability

Keep business errors, final provider outcomes, ambiguous outcomes, and infrastructure failures distinguishable. Adapters translate infrastructure details before the handler maps outcomes to HTTP. Wrap causes with `%w` where callers need `errors.Is` or `errors.As`.

Configure explicit I/O timeouts, close HTTP response bodies, and limit reads where appropriate. Give workers their own lifecycle context and controlled shutdown. Recover persisted work through the worker after request cancellation. Log transfer references, operations, and outcomes without credentials or full account numbers.

## 8. Testing and review

| Boundary | Verify |
| --- | --- |
| Application services | Business validation, duplicate handling, ambiguous outcomes, and dependency errors using small fakes with realistic semantics. |
| HTTP and provider adapters | Input and response contracts, error mapping, timeouts, cancellation, and malformed provider responses using `httptest`. |
| PostgreSQL | Uniqueness, merchant isolation, rollback, atomic claiming, conditional updates, and concurrent funds effects against PostgreSQL. |
| Reconciliation | Verified and incomplete reports, duplicate imports, and concurrent or repeated finalization. |

Test observable behavior and invariants. Use channels, barriers, or explicit completion signals to coordinate concurrent tests. Use an isolated test database and put a deadline on asynchronous waits. Add or update focused regression tests when changing behavior or closing a concrete coverage gap.

Follow the repository's CI and local verification instructions. Typical commands include:

```sh
go test ./...
go vet ./...
go test -race ./...
go test -tags=integration ./...
```

Set up the repository's isolated PostgreSQL and dbmate fixtures before integration testing. For relevant concurrency changes, use the race detector with those integration tests enabled. Report the exact commands, results, skipped checks, and blockers.

## 9. Coding workflow

1. Read `AGENTS.md`, this document, and the applicable business, provider, and database contracts. Trace the active entry points, queries, and tests.
2. Propose one reviewable slice with the affected constructors, dependency contracts, required invariants, and verification steps. For a plan-only request, stop after the proposal.
3. Once implementation is requested, make the scoped change. With multi-agent orchestration, have the planner propose the design, the design reviewer check it against the code, and the implementer own edits.
4. Review the actual diff and run the relevant checks. When a verifier agent is available, give it the acceptance criteria and current diff for independent review. Route actionable failures back to the implementer and verify the updated patch.
5. Finish when the acceptance criteria have evidence or when a concrete blocker prevents verification. Report the blocker and the missing evidence. Count only checks that ran and passed.

Keep this file at the repository root. Preserve the existing `AGENTS.md` instructions and ensure they direct developers and coding agents to read `ARCHITECTURE_RULES.md` before planning, implementing, or reviewing architecture changes.
