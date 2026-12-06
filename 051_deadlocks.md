# Deadlock

A deadlock is a situation where two or more transactions are blocked because each is waiting for a lock that another transaction holds, and none of them can make progress.

## Simple example

- Transaction A locks Row 1 and then tries to lock Row 2
- Transaction B locks Row 2 and then tries to lock Row 1

Now:

- A waits for B to release Row 2
- B waits for A to release Row 1

Neither can continue, so the database detects a circular wait and resolves it by aborting one transaction.

## Why it happens

Databases use locks to maintain consistency. Deadlocks occur when transactions acquire locks in different orders.

Common causes:

- Multiple transactions updating different rows in opposite order
- Long-running transactions holding locks for too long
- Missing indexes causing larger lock ranges
- Large transactions touching many records

## Example in Rails

```ruby
ActiveRecord::Base.transaction do
  account_a.update!(balance: account_a.balance - 100)
  account_b.update!(balance: account_b.balance + 100)
end
```

If another transaction does the reverse order, both can deadlock.

## How databases handle it

Most databases detect deadlocks automatically and choose one transaction as the victim, then rollback that transaction and raise an error such as:

- `Deadlock found when trying to get lock`
- `Lock wait timeout exceeded`

The application can catch that exception and retry the operation.

## How to avoid deadlocks

1. Lock resources in a consistent order
2. Keep transactions short
3. Avoid unnecessary locking
4. Use indexes to reduce lock scope
5. Retry transactions when deadlock exceptions occur

## Rails retry pattern

```ruby
begin
  ActiveRecord::Base.transaction do
    # business logic
  end
rescue ActiveRecord::Deadlocked
  retry
end
```

## Interview answer

> A deadlock is a circular wait condition in a database where two or more transactions are each waiting on a lock held by the other. Since neither can proceed, the database aborts one transaction to break the cycle and allow the system to continue.

## One-line summary

Deadlock = circular dependency on database locks.
