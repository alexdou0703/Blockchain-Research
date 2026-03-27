# decentralized

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "decentralized") OR contains(method, "decentralized")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "decentralized") OR contains(method, "decentralized")
GROUP BY year_category
```
