# Smart contract  Solidity Ethereum   Content-based filtering

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Content-based filtering") OR contains(method, "Smart contract  Solidity Ethereum   Content-based filtering")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Content-based filtering") OR contains(method, "Smart contract  Solidity Ethereum   Content-based filtering")
GROUP BY year_category
```
