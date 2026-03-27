# e-commerce

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "e-commerce") OR contains(method, "e-commerce")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "e-commerce") OR contains(method, "e-commerce")
GROUP BY year_category
```
