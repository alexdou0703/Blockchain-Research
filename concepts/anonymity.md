# anonymity

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "anonymity") OR contains(method, "anonymity")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "anonymity") OR contains(method, "anonymity")
GROUP BY year_category
```
