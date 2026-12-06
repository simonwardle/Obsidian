  
Here’s a quick rundown of how to use the `sqlite3` command-line tool.

### 1. Open or Create a Database

To get started, you open the `sqlite3` tool by giving it the name of a database file. If the file doesn't exist, SQLite will create it for you.

```bash
# This will open the database 'test.db' in the sqlite3 shell
# If test.db doesn't exist, it will be created.
sqlite3 test.db
```

After running this, your terminal prompt will change to `sqlite>`.

### 2. Run SQL Commands

Now you can run any standard SQL command. **Just remember to end every command with a semicolon (`;`)**.

```sql
-- Create a new table called 'users'
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT,
  email TEXT
);

-- Insert some data into the table
INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
INSERT INTO users (name, email) VALUES ('Bob', 'bob@example.com');

-- Select data from the table to view it
SELECT * FROM users;
```

The output for the `SELECT` statement will look something like this:

```
1|Alice|alice@example.com
2|Bob|bob@example.com
```

### 3. Use "Dot Commands" for Utility Tasks

The `sqlite3` tool has special commands that start with a period (`.`). These are not SQL commands; they are for controlling the tool itself. You **don't** need a semicolon for these.

Here are some of the most useful ones:

*   `.tables`: List all the tables in your database.
*   `.schema <table_name>`: Show the `CREATE` statement for a table, so you can see its structure.
*   `.headers on`: Turn on column headers for your query results.
*   `.mode column`: Display results in nicely formatted columns.
*   `.help`: Show a list of all available dot commands.
*   `.quit` or `.exit`: To leave the `sqlite3` shell and return to your regular terminal prompt.

**Example of improving the output:**

```sqlite
sqlite> .headers on
sqlite> .mode column
sqlite> SELECT * FROM users;
id  name   email
--  -----  -------------------
1   Alice  alice@example.com
2   Bob    bob@example.com
```

.mode box is actually better it draws a nice table around the results.

You can save your . commands in ~/.sqliterc and they become permanent see example below.
```
.headers on 
.mode box 
.nullvalue [NULL]
```
### 4. Exit the Tool

When you're finished, just type:

```sqlite
.quit
```

That's the basic workflow! This should be enough to get you started with creating databases, adding data, and querying it from your terminal.

### 5. Passing in Data

If you have a .sql file that has valid SQL in it to say create a table.

```sqlite
CREATE TABLE classes (
    class TEXT,
    description TEXT,
    rowid INTEGER PRIMARY KEY AUTOINCREMENT
);

-- Create the index for quick lookups by class
CREATE INDEX class_idx1 ON classes (class);
```

You can pass this script to you database like this.

```bash
sqlite3 /home/simon/Source/WORK/Open-AI/htons_dev_simonw.sqlite < /home/simon/Source/WORK/Open-AI/UnloadData/create_classes.sql
```

It's also possible to load data from a file.  The following example has a header at line one.

```csv
class,description,rowid
B,"Boiler/Pressure Plant                               ",1
P,"Power Press Plant                                   ",2
L,"Lifting & Handling Plant                            ",3
E,"Electrical & Mechanical Plant                       ",4
W,"Wiring Installations                                ",5
Q,"Quarries/Electrical Plant                           ",6
D,"Local Exhaust Ventil'n Plant                        ",7
H,"Health & Safety Services                            ",8
M,"Micellaneous Plant                                  ",9
X,"Unallocated                                         ",10
Z,"Special                                             ",11
A,"Asbestos                                            ",12
C,"Calibration Laboratory                              ",13
```

tail -n +2 strips the header line, then sqlite3 imports the remaining 13 rows in CSV mode

```bash
tail -n +2 /home/simon/Source/WORK/Open-AI/UnloadData/classes.csv | sqlite3 -cmd ".mode csv" /home/simon/Source/WORK/Open-AI/htons_dev_simonw.sqlite ".import /dev/stdin classes"
```

tail -n +2 outputs a file starting from line 2 onwards, effectively skipping the first line (the CSV header class,description,rowid).

The -n flag specifies a line count. The key is the + prefix:

•  tail -n 5 — last 5 lines of the file
•  tail -n +2 — everything from line 2 to the end (i.e. skip line 1)

Without the +, tail counts backwards from the end. With +, it counts forward from the beginning.

This was needed because sqlite3 .import would try to insert the header row as data, which you don't want.