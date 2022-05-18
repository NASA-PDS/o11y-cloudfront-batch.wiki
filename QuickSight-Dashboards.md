Formula used for calculated field with normalized score (gb_score etc.)

```
(sum(gigabytes) - minOver(sum(gigabytes), [date])) /
(maxOver(sum(gigabytes), [date]) - minOver(sum(gigabytes), [date]))
```