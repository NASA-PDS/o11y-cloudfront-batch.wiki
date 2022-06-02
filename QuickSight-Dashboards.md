- Intro to QuickSight
- QuickSight

<img width="814" alt="image" src="https://user-images.githubusercontent.com/9289796/171526310-a548c721-5e6f-4a9c-83dd-189b8704ddaf.png">


Formula used for calculated field with normalized score (gb_score etc.)

```
(sum(gigabytes) - minOver(sum(gigabytes), [date])) /
(maxOver(sum(gigabytes), [date]) - minOver(sum(gigabytes), [date]))
```