# payment gateway

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "payment gateway") OR contains(method, "payment gateway")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "payment gateway") OR contains(method, "payment gateway")
GROUP BY year_category
```
