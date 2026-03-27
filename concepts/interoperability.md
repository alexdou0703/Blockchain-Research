# interoperability

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "interoperability") OR contains(method, "interoperability")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "interoperability") OR contains(method, "interoperability")
GROUP BY year_category
```
