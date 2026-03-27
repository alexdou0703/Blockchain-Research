# smart contract

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "smart contract") OR contains(method, "smart contract")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "smart contract") OR contains(method, "smart contract")
GROUP BY year_category
```
