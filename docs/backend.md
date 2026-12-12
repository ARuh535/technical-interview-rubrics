# Backend Engineer Rubric

| Skill | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Problem solving | Can't break the problem down | Breaks it down with hints | Clear plan, works through it | Compares two approaches and picks one with reasons |
| Code quality | Code doesn't run or is hard to follow | Runs, but messy names and structure | Clean, readable, sensible functions | Clean, tested, handles edge cases without prompting |
| APIs and data | Unclear on request/response basics | Knows basics, weak on errors and status codes | Designs a clear API with error handling | Covers versioning, pagination and idempotency |
| Databases | Can't model simple data | Models data, misses indexes or relations | Sound schema and queries | Explains indexing and query trade-offs |
| Scaling and reliability | No sense of load or failure | Mentions caching or retries vaguely | Explains caching, queues and timeouts | Plans for failure, monitoring and rollback |
| Communication | Hard to follow | Explains when asked | Talks through decisions | Adjusts depth to the listener |

**Sample questions**
- Design an API for booking interview slots. How do you stop double booking?
- A query got slow after the table grew. How do you find and fix the cause?
- A downstream service times out 2% of the time. What do you change?
