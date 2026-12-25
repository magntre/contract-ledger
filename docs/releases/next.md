# Next release

## What a caller has to do

Copy the folders again, then:

- use the names `from_date` and `to_date` where code set `from` and `to` of `ListAccountLines`;
- handle `DEADLINE_EXCEEDED`: send the same call again a bounded number of times, then stop and tell a person;
- on `PAGE_TOKEN_REFUSED`, start the list again from the first page.

## What an implementation has to do

- Take `from_date` and `to_date` in `ListAccountLines`.
- Answer `DEADLINE_EXCEEDED`, not `UNAVAILABLE`, when its own time limit stopped the work.
- Refuse a page token that it cannot use with `magntre-refusal` `PAGE_TOKEN_REFUSED`.
- Send `magntre-refusal` `NO_SUCH_LEDGER` from `CreateAccount` for a ledger that the tenant does not have.

## Breaking changes

- `ListAccountLinesRequest.from` is now `from_date` and `to` is now `to_date`. The field numbers are unchanged, so the binary wire format is too; generated code takes the new names, and JSON writes `fromDate` and `toDate`.
- A call that the ledger's own time limit stops is answered `DEADLINE_EXCEEDED`, not `UNAVAILABLE`.
- A page token that cannot be used has a refusal reason of its own, `PAGE_TOKEN_REFUSED`.
- `CreateAccount` for a missing ledger now carries `magntre-refusal` `NO_SUCH_LEDGER`.

## Added

- The refusal code `PAGE_TOKEN_REFUSED`.
