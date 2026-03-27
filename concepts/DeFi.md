# DeFi

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "DeFi") OR contains(method, "DeFi")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "DeFi") OR contains(method, "DeFi")
GROUP BY year_category
```
