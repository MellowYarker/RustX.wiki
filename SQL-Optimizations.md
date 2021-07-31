### Note
It might be a good idea to check out the schema page first, to have an idea as to what each table actually stores.

This page will only cover writes, since most reads are performed from Redis anyways. We occasionally read from Postgres, though this mostly occurs on program startup.

# Query Types
When we flush our buffers to disk, up to 7 different queries can execute.
1. Insert new Orders
2. Update old Orders
3. Insert new Pending Orders
4. Delete old Pending Orders
5. Update the total number of orders on the exchange
6. Update any modified Markets
7. Insert new Trades

# Optimizations
Queries 1-4 and 7 have required some form of optimization, while queries 5 & 6 have not. This is because query 5 only modifies a single row, and query 6 modifies `x` rows, where `x <= # markets` on the exchange. In short, these two queries operate on such a small number of rows that they have not needed any optimizations.

As for the other 5 queries, each can insert or modify a massive number of rows depending on the number of elements we store in the program's buffers. 

# Query 1 - Inserts
Suppose we had to insert `100k` new Orders, one approach would be to insert orders one-by-one using a different query each time: `INSERT INTO Orders (...) VALUES (...);`. In this case, each time we execute this statement, the index on the Orders table would need to be updated, the query planner would need to parse and develop and new plan, and it would require a request-response between the client (our application) and the server (postgres). Performing this for each of the `100k` orders would make our writes extremely slow, and we would still have to execute queries 2-4 and 7.

Instead, we use a combination of Prepared Statements and Transactions for batch query execution. For example, we can prepare the following query: `INSERT INTO Orders (...) Values (...);`, which means Postgres only needs to run the query planner once before we insert `100k` orders. The next part, executing in a single transaction, ensures that we only update the Order table's index once *after* the rows have been inserted. The only issue that remains unaddressed here is the large number of messages sent between the client and server, although this gets addressed in queries 3, 4, and 7.

# Query 2 - Updates
Similar to query 1, we use prepared statements and a batch transaction. However, this time we prepare three separate statements, each reflecting the type of update that may have occurred. For example, an order might have been partially filled, making its `filled` count change. Maybe the user decided to simply cancel the order, thereby modifying its `status`, or perhaps the order was completely filled, requiring modification to both `filled` and `status`. We represent these states with the following queries:
```
1. UPDATE Orders SET filled=$1, time_updated=$2 WHERE order_id=$3;
2. UPDATE Orders SET status=$1, time_updated=$2 WHERE order_id=$3;
3. UPDATE Orders SET filled=$1, status=$2, time_updated=$3 WHERE order_id=$4;
```
Thus, we can prepare each statement once, and reuse it for all the updates, then simply execute the required queries (with placeholder values swapped for real values) in a single batch transaction.

# Queries 3, 4, and 7 - Decreasing Communication

