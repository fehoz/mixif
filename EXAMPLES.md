# mixif examples

Worked examples for mixif: each one shows a small input with a cidr overlap problem and the exact report it produces.

## Example 1

```
$ mixif sample1.txt
mixif: record 1: warn (cidr overlap)
```

Exit status: 1.

## Example 2

```
$ mixif sample2.txt
mixif: record 2: fix (cidr overlap)
```

Exit status: 1.

## Example 3

```
$ mixif sample3.txt
mixif: record 3: fix (cidr overlap)
```

Exit status: 1.

