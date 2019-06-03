# Command Injection

- Execute Arbitrary commands 
- Use sleep to identify a vulnerablity
- Or try and get a ping/dns call back
- Can also be blind
- Post exploitation depends on the privileges of the web server 
  - and what tools etc are available



## Break out

- May need to break out of the command that is being run

### Redirection Operators

```
>
<
>>

```

### Encapsulation

```
`command`
```

### Pipes

- Double pipes are an OR operation. 
  - Second command executes if the first command fails 

```
|
||
```

### Ampersands

- Double ampersand is an AND operation
  - Both commands will be run

```
&
&&
```

### Dollar

- Executes the command inside the brackets 

```
$(command)
```

### Semicolon

- Stacks commands
- Second command will execute after the first is finished 
- Doesn't work on windows 

## Good Tool

<https://github.com/commixproject/commix>

```
python commix-py --url="" --data"" --cookie=""
```

## Data Exfiltration

<https://www.contextis.com/en/blog/data-exfiltration-via-blind-os-command-injection>

<https://securitycafe.ro/2017/02/28/time-based-data-exfiltration/>



## Bypasses

### Spaces

```
ping%CommonProgramFiles:~10,-18%8.8.8.8
ping%PROGRAMFILES:~10,-5%8.8.8.8
IFS=,;`cat<<<uname,-a`

test=/ehhh/hmtc/pahhh/hmsswd
${test//hhh\/hm/}
${test//hh??hm/}
```

### Blacklisted Words

```
p'i'n'g
p"i"n"g
p\i\n\g

pi$@ng
echo $0

```

