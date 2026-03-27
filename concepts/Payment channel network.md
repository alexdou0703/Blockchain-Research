# Payment channel network

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Payment channel network") OR contains(method, "Payment channel network")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Payment channel network") OR contains(method, "Payment channel network")
GROUP BY year_category
```
