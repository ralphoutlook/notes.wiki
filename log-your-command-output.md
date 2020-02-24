### log several commands and log them outputs
```
$ script -aq log.$(date +%Y-%m-%d)
```
then exit after you finish your commands
```
$ exit
```
### log only one command
```
$ script -c "tmux --help" log.tmux-usage
```
