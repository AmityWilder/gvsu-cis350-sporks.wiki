The scheduling server ([./src/srv](https://github.com/AmityWilder/gvsu-cis350-sporks/tree/interop/src/srv)), primarily the responsibility of [AmityWilder](https://github.com/AmityWilder), runs as a subprocess of the Python frontend. The frontend and server communicate by sharing files specified by arguments piped through stdio.

Example: `-u ./temp/users.csv`

## Arguments

The Rust local server accepts the following arguments:
- `-u`, `--user`: Users data file path
- `-s`, `--slot`: Time slots data file path
- `-t`, `--task`: Tasks data file path
- `-o`, `--output`: Path to send generated schedule to

Each argument has a default if excluded, and a default file will be automatically generated if the path does not exist (an error will occur if the path DOES exist, but cannot be used).

Use the `--help` argument for the most up-to-date information on usage.

## Proxy Commands
The server also has commands that can be run using `xml-rpc`. The following is a list of valid commands, and how they can be called from Python.

**Note:** `proxy` is a placeholder for whatever you named the return of `xmlrpc.client.ServerProxy("http://127.0.0.1:8080")`.

## `quit`

### Syntax

```py
def quit(p: {}) -> None;
```

### Description

Close the server after completing all ongoing tasks.

### Examples

```py
# request server close
proxy.quit({})
```

## `add_users`

### Syntax

```py
def add_users(p: {'to_add': list[{'name': str}]}) -> list[UserId];
```

### Description

Insert one or more users into the user table. Returns the generated IDs of the newly created users in the order they were provided.

Argument must be an array, even if only adding one.

### Examples

```py
# add a single user named "bob"
proxy.add_users({'to_add': [{'name': "bob"}]})

# add a user named "tom" and a user named "sally"
proxy.add_users({'to_add': [{'name': "tom"}, {'name': "sally"}]})
```

## `add_tasks`

### Syntax

```py
def add_tasks(p: {'to_add': list[{
  'title': str,
  'desc': str | None,
  'deadline': datetime | None,
  'awaiting': list[TaskId] | None,
}]}) -> list[TaskId];
```

### Description

Insert one or more tasks into the user table. Returns the generated IDs of the newly created tasks in the order they were provided.

Argument must be an array, even if only adding one.

### Examples

```py
# add a single task titled "wash dishes"
proxy.add_tasks({'to_add': [{'title': "wash dishes"}]})

# add a task titled "train intern" with a description
proxy.add_tasks({'to_add': [{
  'title': "train intern",
  'desc': "the new intern, joel, needs to be trained on how to work the register.",
}]})

# add a task titled "write budget" that must be completed by November 21, 2006 at 4:30pm
proxy.add_tasks({'to_add': [{
  'title': "write budget",
  'deadline': datetime.strptime("21/11/06 16:30", "%d/%m/%y %H:%M"),
}]})

# add two tasks titled "buy shelves" and "buy products",
# then add a task titled "stock shelves" dependent on both
ids = proxy.add_tasks({'to_add': [{'title': "buy shelves"}, {'title': "buy products"}]})
proxy.add_tasks({'to_add': [{'title': "stock shelves", 'awaiting': ids}]})
```

**See also:** [`datetime`](https://docs.python.org/3/library/datetime.html)