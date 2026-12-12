# CodeSignal ICA practice in Go

The Industry Coding Assessment (ICA) gives you 90 minutes to extend one project across four levels. For the first two levels, practice two skills together. **Make each update obey the rules, then turn the stored state into exactly the output the caller expects.**

## Do you need to write tests?

**Usually, no.** For an automatically graded task, implement the requested methods. Write tests if the prompt asks for them. Otherwise, use the supplied examples and any visible tests to check the signatures, return values, and output format.

- **Scoring.** The ICA score ranges from 200 to 600. Submitting runs the prescribed tests, which can include hidden cases. Passing some tests can earn partial credit.
- **Debugging.** Where the IDE offers custom tests, use them to isolate a failure. They do not affect the score.
- **Regression checks.** Later levels build on earlier behavior. Rerun the earlier tests after changing how records are stored, copied, or looked up.

Follow the rules shown at the start of the assessment, including restrictions on AI and external tools. The examples below are for practice.

## Recognize the operation behind the domain

For stateful exercises, Level 1 often asks you to create, read, update, or delete an entity. Level 2 may ask you to filter, aggregate, rank, or export the same data. These are practice scenarios. The actual requirements can vary.

| Practice system | Level 1 | Level 2 | Possible extensions in Levels 3 and 4 |
| --- | --- | --- | --- |
| In-memory database | Set, get, and delete fields under a key | Scan by prefix and sort field names | Timestamps, TTL, compare-and-set, backup and restore |
| File storage | Add, get, copy, and delete files | Match a prefix and suffix, then rank by size with name as a tie-breaker | Owners, quotas, eviction, compression, snapshots |
| Banking | Create accounts, deposit, and transfer | Rank by total outgoing amount, then account ID | Scheduled payments, cashback, account merges, balance history |
| Worker, flight, or task manager | Create entries and record sessions or status changes | Filter by status, total time, or export ranked summaries | Timed changes, priority queues, undo, historical queries |

**Choose the value you need to rank.** For example, a deposit changes a balance but leaves total spending unchanged. If the query asks for top spenders, track outgoing amounts separately and update them only after a transfer succeeds.

## A 10–15 minute drill for Levels 1 and 2

Use this as a stretch goal for a familiar exercise. CodeSignal's framework brief estimates **10–15 minutes for Level 1** and **20–30 minutes for Level 2**. Start with correct results, then repeat the drill to get faster.

| Elapsed time | What to do |
| --- | --- |
| 0–2 min | Read the signatures, examples, and visible tests. Identify what a missing value returns, which operations may overwrite, and how ties are broken. |
| 2–3 min | Pick the map key and record type. Put shared lookup rules in one helper so later changes such as expiry have one place to go. |
| 3–7 min | Implement the Level 1 methods. Validate everything before mutating state. Check a duplicate and a missing key, then run and submit the level. |
| 7–12 min | For a ranked query, **filter → sort → slice → format**. For an aggregate, scan once and accumulate the answer. |
| 12–15 min | Try a tie at the cutoff, zero matches, and a limit larger than the result. Check earlier behavior again and submit the working solution. |

Start with a map and a scan if the stated limits allow it. Add a heap or secondary index only when the workload warrants maintaining it on every update.

## Four Go patterns to practice

The examples use the standard library in Go 1.21 or later. To try them together, paste the four blocks in order into `store.go`. When adapting them to a starter project, keep its package, method signatures, and return types.

### 1. Store records by ID and centralize lookups

A struct gives you room to add an owner or expiry without replacing the map. This example includes both to illustrate the copy operation below. A nil expiry means the record has no time limit.

```go
package practice

import (
	"cmp"
	"fmt"
	"slices"
	"strings"
)

type Record struct {
	ID       string
	Value    int64
	Owner    string
	ExpireAt *int64
}

type Store struct {
	items map[string]*Record
}

func NewStore() *Store {
	return &Store{items: make(map[string]*Record)}
}

func (s *Store) get(id string) (*Record, bool) {
	rec, ok := s.items[id]
	return rec, ok
}

func (s *Store) Add(id string, value int64) bool {
	if _, exists := s.get(id); exists {
		return false
	}
	s.items[id] = &Record{ID: id, Value: value}
	return true
}
```

This version rejects duplicate IDs and does not enforce expiry. If a later level introduces TTL, pass the operation timestamp into the lookup and apply the specified boundary rule. Make scans use the same rule so expired records disappear from rankings too.

### 2. Rank matches by value, then by ID

Here, higher values come first. Equal values sort by ID in ascending order. A zero limit returns an empty slice and a negative limit means no cap. Adapt those choices to the prompt.

```go
func (s *Store) TopByPrefix(prefix string, limit int) []string {
	matched := make([]*Record, 0)
	for id := range s.items {
		if !strings.HasPrefix(id, prefix) {
			continue
		}
		if rec, ok := s.get(id); ok {
			matched = append(matched, rec)
		}
	}

	slices.SortFunc(matched, func(a, b *Record) int {
		if c := cmp.Compare(b.Value, a.Value); c != 0 {
			return c
		}
		return cmp.Compare(a.ID, b.ID)
	})

	if limit >= 0 && limit < len(matched) {
		matched = matched[:limit]
	}

	out := make([]string, len(matched))
	for i, rec := range matched {
		out[i] = fmt.Sprintf("%s(%d)", rec.ID, rec.Value)
	}
	return out
}
```

Try adding `("f2", 8)`, `("f1", 8)`, `("f3", 12)`, and `("x", 99)`. Then `TopByPrefix("f", 2)` should return `[]string{"f3(12)", "f1(8)"}`. The prefix excludes the highest value, and the tie-breaker decides which of the two eights survives the cutoff.

For **n** records and **m** matches, the scan and sort take **O(n + m log m)** time and **O(m)** extra space for bounded-length strings. Compare values directly to avoid overflow from subtraction. Format after sorting so numbers are compared numerically.

### 3. Initialize nested maps on writes

For a database keyed by both record and field, use a separate map for each record. A missing read should leave the database unchanged.

```go
type FieldRecord struct {
	Val string
}

type DB map[string]map[string]*FieldRecord

func (db DB) SetField(key, field, value string) {
	if db[key] == nil {
		db[key] = make(map[string]*FieldRecord)
	}
	db[key][field] = &FieldRecord{Val: value}
}

func (db DB) GetField(key, field string) (string, bool) {
	rec, ok := db[key][field]
	if !ok {
		return "", false
	}
	return rec.Val, true
}
```

Initialize the outer map with `db := make(DB)`. Reading a missing inner map is safe in Go. The boolean distinguishes a stored empty string from an absent field.

### 4. Copy a record without sharing mutable state

Assigning the source pointer to the destination makes both IDs refer to the same record. Copying the struct separates the records, but any pointer fields still refer to the same data. Here the expiry needs its own copy.

```go
func (s *Store) Copy(srcID, dstID string) bool {
	src, ok := s.get(srcID)
	if !ok {
		return false
	}
	if _, exists := s.get(dstID); exists {
		return false
	}

	cp := *src
	cp.ID = dstID
	if src.ExpireAt != nil {
		expiry := *src.ExpireAt
		cp.ExpireAt = &expiry
	}
	s.items[dstID] = &cp
	return true
}
```

This version rejects an existing destination, including a self-copy. For snapshots or rollback, also copy any mutable slices, maps, or nested records that must evolve independently.

## Before moving to Level 3

- [ ] **Self-operations.** Check whether copying or transferring to the same ID fails or succeeds without changes.
- [ ] **Collisions.** Try adding the same ID twice and copying over an existing destination. Verify both the return value and the final state.
- [ ] **Missing records.** A failed copy, delete, or transfer should leave no new entries or partial updates.
- [ ] **Empty results.** Check whether the caller expects `nil`, `[]string{}`, `""`, or `false`. Go's `reflect.DeepEqual` distinguishes nil and empty slices.
- [ ] **Ranking.** Try zero, one, and more results than exist. Check ties at the cutoff and whether zero-activity records qualify.
- [ ] **Matching and formatting.** Try an empty prefix, a suffix, and mixed case. Check spaces and delimiters in `file1(100)` versus `file1 (100)`.
- [ ] **Numeric boundaries.** Match the required types. Check zero and negative amounts, insufficient funds, and overflow when accumulating totals or adding a TTL to a timestamp.

## Sources

- [CodeSignal ICA rules and scoring](https://support.codesignal.com/hc/en-us/articles/19116922232983-What-are-the-Industry-Coding-Assessment-ICA-rules)
- [CodeSignal Industry Coding Skills Evaluation Framework, pp. 1–2 (PDF)](https://discover.codesignal.com/rs/659-AFH-023/images/Industry-Coding-Skills-Evaluation-Framework-CodeSignal-Skills-Evaluation-Lab-Short.pdf)
- [CodeSignal Cloud IDE and submission behavior](https://support.codesignal.com/hc/en-us/articles/360039872914-What-is-the-CodeSignal-Cloud-IDE-Coding-Environment)
- [CodeSignal custom tests for single-function questions](https://support.codesignal.com/hc/en-us/articles/8105682814487-Creating-custom-test-cases-for-single-function-questions)
