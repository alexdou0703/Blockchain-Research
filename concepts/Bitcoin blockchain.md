# Bitcoin blockchain

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Bitcoin blockchain") OR contains(method, "Bitcoin blockchain")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Bitcoin blockchain") OR contains(method, "Bitcoin blockchain")
GROUP BY year_category
```
