This is a hermetic test case that ensures zizmor can follow nested annotated Git tags in a SHA256 Git repo.

In this case, we have:

```
v1.0 -> v1 -> v1.0.0 -> 42da48a51cdd9cbbc54653009000b53d12fbf0ec79402868aab1f051c2cbe23a
```

...where each of the tags is an annotated tag rather than a lightweight tag.
