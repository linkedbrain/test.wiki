## Execute a specific command from the history using !n

`
$ !4
service sshd restart
`

## Execute a command with keywords using !string and !?string

`
$ !ps
ps -ef | grep http
`


```
$ !?apache
/usr/local/apache2/bin/apachectl restart
```