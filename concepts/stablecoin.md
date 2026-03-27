# stablecoin

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "stablecoin") OR contains(method, "stablecoin")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "stablecoin") OR contains(method, "stablecoin")
GROUP BY year_category
```
