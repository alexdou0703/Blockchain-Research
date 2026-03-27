# Smart contract  Solidity Ethereum   Giao thức off-chain

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Giao thức off-chain") OR contains(method, "Smart contract  Solidity Ethereum   Giao thức off-chain")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Giao thức off-chain") OR contains(method, "Smart contract  Solidity Ethereum   Giao thức off-chain")
GROUP BY year_category
```
