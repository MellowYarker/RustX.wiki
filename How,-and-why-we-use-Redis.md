This page briefly describes the problems that lead to me picking Redis, as well as how I implemented solutions.

These features are listed in the order that they were implemented.

**Note**: These features are still in the `RED` feature branch. Links may be broken.

## Maintaining a Consistent View of an Account's Trades
Trade data is different from most data on the exchange, as it remains static after it's created. We don't need it for future exchange, or even account operations, aside from a rare occurrence like allowing a user to view their past trades, or keeping track of ownership.

For these reasons, trade data really doesn't need to be in RAM, and it especially doesn't need to be taking up our application's address space. The ideal place to store trade data is on disk, but there are scenarios where storing it in RAM, at least temporarily, is essential. 

Suppose we are flushing Trade buffer to disk. This process takes some time, maybe seconds, maybe minutes, possibly even hours (factors include disk speed, number of inserts, etc). Then, for an unknown period of time, we cannot be sure that the database is fully consistent and will have the most recent trades of the user. As stated earlier, we really don't want to waste our limited RAM on storing trades, but we need to have a fast way to store and access this data during the period of uncertainty.

This is a great opportunity for a remote key-value store like Redis. We can just associate a list of trades to a user, and over time we can grow the list as more trades are executed, or shrink the list as trades make their way into our Postgresql server (TODO still).

### Implementation
During program execution, we cache users in our app when they submit/cancel orders, or have orders filled by someone else. While a user is in cache, we keep track of any new trades that occur, and once the user is evicted (either normal eviction or on controlled shutdown of the exchange) we write all new trades to Redis.

An order is converted into a trade in one of 2 ways, either the order is the *filled*, i.e it was pending and a new order came along and filled it, or the order is the *filler*--it is the new order that filled an old one.

We differentiate trades in this way on an account basis. In any trade, there is a filler order and a filled order, so one account will store the trade in their `filled` list, and the other in their `filler` list. We use the following keys: `filled:user_id` and `filler:user_id`.

## Fast Access to User Accounts
This is a simple performance enhancement, but under high user request load it can be pretty important. Previously, we read users straight from Postgres; an approach that performed poorly when lots of different users made requests. In a realistic scenario, most of the high frequency users would remain in the in-app cache, but for the simulations I ran (in which users are randomly picked), decreasing access times made a significant runtime impact.

We store basic account information like username, user_id, and passwords in Redis. This entire program is currently a security nightmare, and so if I have time I'll consider `hash + salting` passwords, and plugging any sql injection vulnerabilities, but for now this is what we've got. We also have a `user_id --> username` mapping to help us determine which orders belong to which user quickly. This is something that comes up when we process trades on the exchange, since `Orders` store an associated `user_id`, rather than the username (data compaction reasons); see [update_single_user()](https://github.com/MellowYarker/RustX/blob/e39d13d40c26bcd0db1120a3845548609aff4327/src/account.rs#L544).

**User Accounts**
- `user:username`

**User ID --> Username**
- `id:user_id`

## Fetching Pending Orders
Pending Order Ref Count
- `active_markets:id`
