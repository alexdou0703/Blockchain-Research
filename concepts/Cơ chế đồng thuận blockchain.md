# Cơ chế đồng thuận blockchain

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Cơ chế đồng thuận blockchain") OR contains(method, "Cơ chế đồng thuận blockchain")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Cơ chế đồng thuận blockchain") OR contains(method, "Cơ chế đồng thuận blockchain")
GROUP BY year_category
```
