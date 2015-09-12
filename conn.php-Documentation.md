# conn.php
The main idea of the `conn.php` file is to connect to and get data from the MySQL server where CoreProtect data is stored.  You can easily use this as an API.  The output will always be in JSON format unless the code somehow fails itself.

## Input
You can give inputs only through GET method.  The option for POST method might be added in the future.

When no input is given, it will assume the block placement history is wanted within last 30 actions.  However, you will most likely not want to just look at the _boring_ block history with this page forever.  This takes quite a few inputs:
- a
- b
- e
- r
- u
- eu
- xyz
- xyz2
- date
- lim
- offset
- keyword

### The Default
Making a request to the `conn.php` page is basically the same as making a request to the `conn.php?a=block&lim=30` page.

### `a`, `b`, `e`, `r`, `u`, and `eu`
The first five are pretty much straightforward-- except for the "e" (third) one.  The four input parameters are essentially the same as if you were looking up data from within the Minecraft server (the one where you start with "/co l").  The e will exclude blocks, but not the usernames.  To make a username-exclusive search, you should use the eu parameter.  If a nonexistent block name is written in e parameter (such as username), it will result in an error.  Likewise, if a nonexistent block name is written in b parameter, and if a nonexistant username is written in u or eu parameter, it will result in an error.

In addition, if you want to use the `r` parameter, you must specify the `xyz` parameter as well.

### `xyz` and `r` vs. `xyz` and `xyz2`
Parameter `xyz` can be used to define the center point when used with `r`, or a corner if used with `xyz2`.  If this is used as a center point with `r` radius, it is basically similar to standing in somewhere on the Minecraft server and making a block lookup with `r` parameter.  If this is used as a corner with `xyz2` corner, it is similar to making a WorldEdit selections from a corner to corner and doing a block history lookup on the area-- except you cannot do that on the server (as far as I know; I might be wrong on this one).

### `date`
`date` might look very innocent, but it is actually looking for seconds after the epoch (January 1st, 1970), or the UNIX time.  If you want to use this, you will need a means of converting readable date to the UNIX time.  This will make the search start from the said date rather than the latest lookup date possible.

### `lim`
`lim` limits your query results so to save time and space.  Default, as mentioned above, is 30.

### `offset`
`offset` offsets the query results.  This is especially useful when you want to make pages with the lookup web interface.

### `keyword`
This only applies to the chat and command (and words written on signs in the future!) lookup.  It takes parts of the words you search for and matches it with every chat or command query.

## Output
The first part of the output object/array will always contain success/failure information, and the second part will contain the actual data from the MySQL server.  Awesome!

I need to rest, so I will finish typing this up later on.