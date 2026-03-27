# Smart contract  Solidity Ethereum

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum") OR contains(method, "Smart contract  Solidity Ethereum")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum") OR contains(method, "Smart contract  Solidity Ethereum")
GROUP BY year_category
```
