---
title: "How to make SQL queries with Claude"
source_url: https://github.com/anthropics/claude-cookbooks/blob/main/misc/how_to_make_sql_queries.ipynb
description: "Generate SQL queries from natural language questions using Claude with database schema context."
published: 2024-03-03
---

# How to make SQL queries with Claude

In this notebook, we'll explore how to use Claude to generate SQL queries based on natural language questions. We'll set up a test database, provide the schema to Claude, and demonstrate how it can understand and translate human language into SQL queries.

## Setup

First, let's install the necessary libraries and setup our Anthropic client with our API key.

```python
# Install the necessary libraries
%pip install anthropic
```

```python
# Import the required libraries
import sqlite3

from anthropic import Anthropic

# Set up the Claude API client
client = Anthropic()
MODEL_NAME = "claude-opus-5-5"
```

## Creating a Test Database

We'll create a test database using SQLite and populate it with sample data:

```python
# Connect to the test database (or create it if it doesn't exist)
conn = sqlite3.connect("test_db.db")
cursor = conn.cursor()

# Create a sample table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS employees (
        id INTEGER PRIMARY KEY,
        name TEXT,
        department TEXT,
        salary INTEGER
    )
""")

# Insert sample data
sample_data = [
    (1, "John Doe", "Sales", 50000),
    (2, "Jane Smith", "Engineering", 75000),
    (3, "Mike Johnson", "Sales", 60000),
    (4, "Emily Brown", "Engineering", 80000),
    (5, "David Lee", "Marketing", 55000),
]
cursor.executemany("INSERT INTO employees VALUES (?, ?, ?, ?)", sample_data)
conn.commit()
```

## Generating SQL Queries with Claude

Now, let's define a function to send a natural language question to Claude and get the generated SQL query:

````python
# Define a function to send a query to Claude and get the response
def ask_claude(query, schema):
    prompt = f"""Here is the schema for a database:

{schema}

Given this schema, can you output a SQL query to answer the following question? Only output the SQL query and nothing else. Do not wrap it in a code block.

Question: {query}
"""

    response = client.messages.create(
        model=MODEL_NAME, max_tokens=2048, messages=[{"role": "user", "content": prompt}]
    )
    # The response can start with a thinking block, so read the text block rather than content[0].
    sql = next(block.text for block in response.content if block.type == "text").strip()
    # Strip a Markdown code fence if the model added one anyway.
    return sql.removeprefix("```sql").removeprefix("```").removesuffix("```").strip()
````

We'll retrieve the database schema and format it as a string:

```python
# Get the database schema
schema = cursor.execute("PRAGMA table_info(employees)").fetchall()
schema_str = (
    "CREATE TABLE EMPLOYEES (\n" + "\n".join([f"{col[1]} {col[2]}" for col in schema]) + "\n)"
)
print(schema_str)
```

*Output:*

```text
CREATE TABLE EMPLOYEES (
id INTEGER
name TEXT
department TEXT
salary INTEGER
)
```

Now, let's provide an example natural language question and send it to Claude:

```python
# Example natural language question
question = "What are the names and salaries of employees in the Engineering department?"
# Send the question to Claude and get the SQL query
sql_query = ask_claude(question, schema_str)
print(sql_query)
```

*Output:*

```text
SELECT name, salary
FROM EMPLOYEES
WHERE department = 'Engineering';
```

## Executing the Generated SQL Query

Finally, we'll execute the generated SQL query on our test database and print the results:

```python
# Execute the SQL query and print the results
results = cursor.execute(sql_query).fetchall()

for row in results:
    print(row)
```

*Output:*

```text
('Jane Smith', 75000)
('Emily Brown', 80000)
```

Don't forget to close the database connection when you're done:

```python
# Close the database connection
conn.close()
```
