# Exercise: Database And Linux

## SQL Practice

```sql
-- Query all users
select * from users;

-- Query one user by ID
select * from users where id = 1;

-- Fuzzy search by username
select * from users where username like '%test%';

-- Query latest 10 orders
select * from orders order by created_at desc limit 10;

-- Count orders by status
select status, count(*) from orders group by status;

-- Query paid orders for one user
select * from orders where user_id = 1001 and status = 'paid';

-- Join user and order data
select u.username, o.id, o.status
from users u
join orders o on u.id = o.user_id
where u.id = 1001;

-- Query orders created today
select * from orders where created_at >= current_date;
```

## Linux Practice

```bash
# Show current path
pwd

# List files
ls -lah

# View a log file
cat app.log

# Watch new log lines
tail -f app.log

# Search errors
grep "ERROR" app.log

# Search by request ID
grep "requestId=abc123" app.log

# Find log files
find /var/log -name "*.log"

# Check Java processes
ps -ef | grep java
```

## Scenario Practice

Problem: user says payment failed.

Investigation path:

1. Reproduce the payment operation.
2. Capture the API request and response.
3. Query the order table by user ID or order ID.
4. Search logs by order ID, user ID, or request ID.
5. Compare front-end message, API response, database state, and log error.

