## How do I wrap lines to 80 characters wide?

Using command mode, pipe selected text into [fold](https://unix.stackexchange.com/questions/25173/how-can-i-wrap-text-at-a-certain-column-size) or [wrap](https://linux.die.net/man/1/wrap):

`:|fold -w 80 -s`

`:|wrap -w 80`


