The scheduling server ([./src/srv](TODO)), primarily the responsibility of [AmityWilder](https://github.com/AmityWilder), runs as a subprocess of the Python frontend. The frontend and server communicate by sharing files specified by arguments piped through stdio.

Example: `-u ./temp/users.csv`