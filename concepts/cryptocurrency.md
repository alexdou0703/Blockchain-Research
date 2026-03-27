# cryptocurrency

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "cryptocurrency") OR contains(method, "cryptocurrency")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "cryptocurrency") OR contains(method, "cryptocurrency")
GROUP BY year_category
```
