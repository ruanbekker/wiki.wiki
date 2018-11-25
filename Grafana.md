## Variables:

Create a hostname variable:

```
{"find": "terms", "field": "host.name"}
```

Template variable rack:

```
{"find": "terms", "field": "rack", "query":"*"}
```

Template variable host:

```
{"find": "terms", "field": "hostname", "query": "rack:$rack"}
```