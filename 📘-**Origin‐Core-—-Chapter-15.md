15.1 Overview

Origin-Core’s Data Layer is built on three core principles:

No ORM
No magic attributes, no hidden queries, no dynamic relationship loading.

Predictable SQL
Every query is explicitly written, parameterized, profile-able, and logged.

Minimal Attack Surface
All input passes through a strict Data Safety Layer that eliminates injection vectors.

The result is a data architecture that is:

transparent

stable

easy to audit

easy to optimize

resistant to injection

consistent across universes

15.2 Data Layer Structure
/data/
  repo/              // Repositories (read/write logic)
  query/             // Parameterized SQL files
  map/               // Row-to-entity mappers
  types/             // Strongly typed data structures
  tx/                // Transaction helpers

This structure ensures responsibilities are cleanly separated.

15.3 Repository Pattern (Strict Version)

Origin-Core uses a strict repository pattern, not a flexible one.

Each repository:

is universe-safe

exposes clear methods

uses parameterized SQL only

returns typed results

cannot perform cross-repo joins

cannot modify schema

cannot create SQL strings dynamically

Example:
class EnvLinkRepo {
    public function get(int $id): ?EnvLink {
        return DB::fetchOne(
            'env_link.get_by_id',
            ['id' => $id],
            EnvLinkMapper::class
        );
    }
}

15.4 SQL Files (Static, Parameterized)

All SQL lives in dedicated .sql files inside /data/query/.

Example:
-- env_link.get_by_id.sql
SELECT *
FROM env_links
WHERE id = :id
LIMIT 1;

Rules:

Only named parameters allowed (:id, :uid, :status)

No string concatenation

No dynamic ORDER/GROUP/LIMIT

No partial SQL templates

No raw user input injected

If query is invalid → U15-SQL-01.

15.5 DB Access API

Origin-Core exposes a small, safe API:
DB::fetchOne($query, $params, $mapper);
DB::fetchAll($query, $params, $mapper);
DB::execute($query, $params);
DB::transaction(fn() => ... );

This is intentionally minimal.

What it blocks:

DB::raw()

arbitrary PDO calls

dynamic building of SQL

binding unknown parameters

schema modifications at runtime

15.6 Row Mapping (Entity Mappers)

Mappers convert rows → typed objects.

No arrays.

Example:
class EnvLinkMapper {
    public static function map(array $row): EnvLink {
        return new EnvLink(
            id: (int)$row['id'],
            userId: (int)$row['user_id'],
            token: $row['token'],
            createdAt: new DateTimeImmutable($row['created_at']),
        );
    }
}

If a mapper encounters invalid types → U15-MAP-01.

15.7 Strongly Typed Entities

Each entity (e.g., EnvLink, TrackLink, User) is immutable:
readonly class EnvLink {
    public function __construct(
        public int $id,
        public int $userId,
        public string $token,
        public DateTimeImmutable $createdAt,
    ) {}
}

No mutable public properties.
No magic getters.
No optional fields unless schema defines them.

15.8 Transaction Model

Origin-Core uses explicit transaction blocks:
DB::transaction(function() use ($data) {
    DB::execute('env_link.insert', [...]);
    DB::execute('env_link_hit.insert', [...]);
});

Rules:

No nested transactions

No auto-commit magic

All exceptions abort the transaction

Long-running logic forbidden inside a transaction

If nested → U15-TX-01.

15.9 Query Profiling

Kernel logs query metadata:

query name

execution time

rows returned

parameter count

RID (request ID)

It never logs:

actual SQL

raw parameter values

sensitive identifiers

access tokens

Profiling uses “logical names” only:
[DB][RID=8LXH2] env_link.get_by_id (t=1.8ms, rows=1)

15.10 Data Safety Enforcement

All database interaction goes through the Data Safety Layer:

❌ Forbidden

raw PDO

string concatenation

passing user input to SQL without validation

dynamic ORDER BY

dynamic WHERE composition

direct use of fetch()

✔ Allowed

static SQL files

validated parameters

safe type conversion

strongly typed entities

15.11 Cache Layer (Optional)

Repositories may expose read-through cache:

request-local

TTL-based

invalidated on write

never stores partial rows

cache key = hash(query_name + params)

Cache is optional and must not affect correctness.

15.12 Error Model (Data Layer)
Error                                      Description
U15-SQL-01                                 query file missing or invalid
U15-SQL-02                                 unbound parameter
U15-MAP-01                                 mapping failure
U15-TX-01                                  invalid transaction nesting
U15-INPUT-01                               invalid input type for repository

Errors are normalized before leaving the Kernel.
