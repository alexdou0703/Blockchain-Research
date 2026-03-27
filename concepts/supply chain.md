# supply chain

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "supply chain") OR contains(method, "supply chain")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "supply chain") OR contains(method, "supply chain")
GROUP BY year_category
```
