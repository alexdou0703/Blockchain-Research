# micropayment

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "micropayment") OR contains(method, "micropayment")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "micropayment") OR contains(method, "micropayment")
GROUP BY year_category
```
