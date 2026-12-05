# 🔗 includes vs joins in Rails

Both `includes` and `joins` are used to work with associations in Rails, but they serve **different purposes**.

---

## 🟢 1. includes (Adaptive Eager Loading)

### 👉 Idea:
Used to **avoid N+1 queries** by loading associated data in advance. Rails chooses whether to use separate queries or a join, depending on how the relation is used.

---

### 🧠 Problem (N+1 Query)
```ruby
users = User.all

users.each do |user|
  puts user.posts.map(&:title)
end
```

👉 This runs:
- 1 query for users
- N queries for posts ❌ Total = N+1 queries (slow)

---

### ✅ Solution with includes
```ruby
users = User.includes(:posts)

users.each do |user|
  puts user.posts.map(&:title)
end
```

👉 This runs:
- 1 query for users
- 1 query for posts ✅ Total = 2 queries

---

### ⚙️ How It Works

Rails may use:
- Separate queries (most common)
- OR `LEFT OUTER JOIN` (if needed)

Use `includes` when you want Rails to handle the loading strategy for you.

---

### 👍 When to Use

- When you need associated data
- To improve performance
- Avoid N+1 problems

---

### ⚠️ Key Point

`includes` is primarily about **loading data**. It can also be used with conditions on an associated table; Rails may need `references` to treat that table as part of the query.

---

## 🔵 2. preload (Separate-Query Eager Loading)

### 👉 Idea:
Loads associated records in separate queries to avoid N+1 queries. Unlike `includes`, `preload` always uses separate queries and does not join association tables into the main query.

### ✅ Example
```ruby
users = User.preload(:posts)
```

Typically runs one query for users and another for all their posts. Accessing `user.posts` then uses the preloaded records.

### 👍 When to Use

- When you want to avoid N+1 queries and prefer separate queries
- When the association is only needed for display/use, not for filtering or ordering the users

### ⚠️ Key Point

Conditions on the associated table cannot be used to filter this query through `preload`; use `joins` or `eager_load` for that.

---

## 🟣 3. eager_load (Join-Based Eager Loading)

### 👉 Idea:
Loads associated records with a `LEFT OUTER JOIN`, in a single SQL query. It both loads the association and makes the joined table available for conditions and ordering.

### ✅ Example
```ruby
users = User.eager_load(:posts)
```

Typically generates SQL with a `LEFT OUTER JOIN` between users and posts. Rails deduplicates the joined rows when it builds the user and post objects.

### ✅ Example with condition
```ruby
User.eager_load(:posts).where(posts: { published: true })
```

👉 Fetches users matching the condition and eager-loads their posts. Conditions can affect which joined rows are returned and therefore which posts are loaded.

### 👍 When to Use

- When you need association data and need to filter or order by associated columns
- When you specifically want join-based eager loading

### ⚠️ Key Point

The join can produce many repeated rows in the SQL result, especially for collections, so a single query is not always faster than separate queries.

---

## 🔴 4. joins

### 👉 Idea:
Used to **filter/query** data using associations.

---

### ✅ Example
```ruby
users = User.joins(:posts)
```

👉 Generates SQL:
```sql
SELECT users.* FROM users
INNER JOIN posts ON posts.user_id = users.id
```

---

### 🧠 Behavior

- Uses `INNER JOIN`
- Returns only matching records

👉 Users without posts ❌ NOT included

---

### 👍 When to Use

- When filtering based on association
- When writing conditions on joined tables

---

### ✅ Example with condition
```ruby
User.joins(:posts).where(posts: { published: true })
```

👉 Fetch users who have published posts

---

### ⚠️ Key Point

`joins` does **NOT** preload data → Accessing `user.posts` later can still cause N+1

---

## ⚔️ includes vs preload vs eager_load vs joins

| Feature | includes | preload | eager_load | joins |
|---|---|---|---|---|
| Purpose | Avoid N+1; Rails chooses strategy | Avoid N+1 with separate queries | Avoid N+1 with a `LEFT OUTER JOIN` | Filtering/querying through associations |
| Typical SQL | Separate queries; may join when needed | Separate queries | One joined query | One joined query |
| Join Type | May use `LEFT OUTER JOIN` | None | `LEFT OUTER JOIN` | `INNER JOIN` by default |
| Loads association data | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |
| Keeps parents without matches | Usually ✅ | ✅ | ✅ (unless conditions exclude them) | ❌ |

---

## 🔥 Combining includes + joins

Sometimes you need both:
```ruby
User.includes(:posts)
    .where(posts: { published: true })
    .references(:posts)
```

👉 This makes Rails use a join for the condition and eager-load the association. For an explicit join-based eager load, use `eager_load`; for separate-query loading alongside a join filter, use `joins(:posts).preload(:posts)`.
