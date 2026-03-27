# Blockchain phân tán

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Blockchain phân tán") OR contains(method, "Blockchain phân tán")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Blockchain phân tán") OR contains(method, "Blockchain phân tán")
GROUP BY year_category
```
