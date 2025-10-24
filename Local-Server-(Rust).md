The scheduling server ([./src/srv](TODO)) runs as a subprocess of the Python frontend.
The frontend and server communicate primarily by sharing files specified by arguments piped through stdio.

Example: `-u ./temp/users.csv`