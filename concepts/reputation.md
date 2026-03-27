# reputation

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "reputation") OR contains(method, "reputation")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "reputation") OR contains(method, "reputation")
GROUP BY year_category
```
