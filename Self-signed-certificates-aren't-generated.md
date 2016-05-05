Hi @sshipway,

I am attempting to run your Registry Rancher template, and my Portus container isn't generating self-signed certificates. This is a minor inconvenience. The openssl command in startup.sh yields the following:

```
Creating Certificate
error on line 353 of /dev/fd/63
139851518850704:error:0E079065:configuration file routines:DEF_LOAD_BIO:missing equal sign:conf_def.c:362:line 353
```

Thanks!