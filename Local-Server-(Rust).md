The scheduling server ([./src/srv](https://github.com/AmityWilder/gvsu-cis350-sporks/tree/interop/src/srv)), primarily the responsibility of [AmityWilder](https://github.com/AmityWilder), runs as a subprocess of the Python frontend. The frontend and server communicate by sharing files specified by arguments piped through stdio.

Example: `-u ./temp/users.csv`

# Arguments

The Rust local server accepts the following arguments:
- `-u`, `--user`: Users data file path
- `-s`, `--slot`: Time slots data file path
- `-t`, `--task`: Tasks data file path
- `-o`, `--output`: Path to send generated schedule to

Each argument has a default if excluded, and a default file will be automatically generated if the path does not exist (an error will occur if the path DOES exist, but cannot be used).

Use the `--help` argument for the most up-to-date information on usage.

# Proxy Commands
The server also has commands that can be run using `xml-rpc`. The following is a list of valid commands, and how they can be called from Python.

**Note:** `proxy` is a placeholder for whatever you named the return of `xmlrpc.client.ServerProxy("http://127.0.0.1:8080")`.

## List

- [`add_rules`](#add_rules)
- [`add_slots`](#add_slots) &mdash; *not yet implemented*
- [`add_tasks`](#add_tasks)
- [`add_users`](#add_users)
- [`get_rules`](#get_rules) &mdash; *not yet implemented*
- [`get_slots`](#get_slots) &mdash; *not yet implemented*
- [`get_tasks`](#get_tasks) &mdash; *not yet implemented*
- [`get_users`](#get_users) &mdash; *not yet implemented*
- [`pop_rules`](#pop_rules) &mdash; *not yet implemented*
- [`pop_slots`](#pop_slots) &mdash; *not yet implemented*
- [`pop_tasks`](#pop_tasks) &mdash; *not yet implemented*
- [`pop_users`](#pop_users) &mdash; *not yet implemented*
- [`quit`](#quit)

## `add_rules`

**! To be implemented !**

### Syntax

```py
def add_rules(p: {'to_add': dict[
  UserId,
  list[{
    'start': datetime,
    'end': datetime,  # must be >= `start`
    'pref': float,    # must be between -1 and +1, or exactly +/-infinity
  }]
]}) -> list[UserId];
```

### Description

Add one or more availability rules to one or more users, returning a list of any IDs that failed to be modified (ex: user with that ID did not exist).

## `add_slots`

**! To be implemented !**

### Syntax

```py
def add_slots(p: {'to_add': list[{
  'start': datetime,
  'end': datetime,          # must be >= `start`
  'min_staff': int | None,  # cannot be negative; None is equivalent to 0
  'name': str | None,
}]}) -> None;
```

### Description

Insert one or more slots into the slot list.

Argument must be an array, even if only adding one.

### Examples

```py
# add a single slot requiring at least 3 staff on duty
proxy.add_slots({'to_add': [{
  'start': datetime.strptime("21/11/06 16:30", "%d/%m/%y %H:%M"),
  'end': datetime.strptime("21/11/06 18:30", "%d/%m/%y %H:%M"),
  'min_staff': 3,
}]})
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

## `get_slots`

**! To be implemented !**

### Syntax

```py
def get_slots(p: {
  'starting_before': datetime | None,
  'starting_after': datetime | None,
  'ending_before': datetime | None,
  'ending_after': datetime | None,
  'min_staff_min': int | None,  # must be positive
  'min_staff_max': int | None,  # must be positive and >= `min_staff_min`
  'name_pat': str | None,       # regex
}) -> list[{
  'start': datetime,
  'end': datetime,
  'min_staff': int | None,      # will always be >=1 if not None
  'name': str | None,
}];
```

### Description

Returns an array of all current slots

## `get_tasks`

**! To be implemented !**

### Syntax

```py
def get_tasks(p: {
  'ids': list[TaskId] | None,
  'title_pat': str | None,
  'desc_pat': str | None,
  'deadline_before': datetime | None,
  'deadline_after': datetime | None,
}) -> list[dict[
  TaskId, {
    'title': str,
    'desc': str | None,
    'deadline': datetime | None,
    'awaiting': list[TaskId] | None,
  }
]];
```

### Description

Returns a dictionary of all current tasks, filtered by the parameters.

Each filter parameter is combined as "and". Parameters that are `None` will be ignored.

## `get_users`

**! To be implemented !**

### Syntax

```py
def get_users(p: {
  'ids': list[UserId] | None,
  'name_pat': str | None,
}) -> list[{'name': str}];
```

### Description

Returns a dictionary of all current users, filtered by the parameters.

Each filter parameter is combined as "and". Parameters that are `None` will be ignored.

## `pop_slots`

**! To be implemented !**

### Syntax

**TBD**

### Description

Removes one or more slots.

Argument must be an array, even if only removing one.

## `pop_tasks`

**! To be implemented !**

### Syntax

```py
def pop_tasks(p: {'to_pop': list[TaskId]}) -> list[TaskId];
```

### Description

Removes tasks by ID, returning a list of any IDs that failed to be removed (ex: task with that ID did not exist).
If all requested removals were successful, the list will be empty.

Argument must be an array, even if only removing one.

## `pop_users`

**! To be implemented !**

### Syntax

```py
def pop_users(p: {'to_pop': list[UserId]}) -> list[UserId];
```

### Description

Removes users by ID, returning a list of any IDs that failed to be removed (ex: user with that ID did not exist).
If all requested removals were successful, the list will be empty.

Argument must be an array, even if only adding one.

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