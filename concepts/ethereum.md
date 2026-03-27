# ethereum

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "ethereum") OR contains(method, "ethereum")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "ethereum") OR contains(method, "ethereum")
GROUP BY year_category
```
