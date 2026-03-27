# Smart contract  Solidity Ethereum   Token ERC-20  DApp  Decentralized Applicatio

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Token ERC-20  DApp  Decentralized Applicatio") OR contains(method, "Smart contract  Solidity Ethereum   Token ERC-20  DApp  Decentralized Applicatio")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Token ERC-20  DApp  Decentralized Applicatio") OR contains(method, "Smart contract  Solidity Ethereum   Token ERC-20  DApp  Decentralized Applicatio")
GROUP BY year_category
```
