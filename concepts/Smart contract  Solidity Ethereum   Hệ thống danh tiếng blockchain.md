# Smart contract  Solidity Ethereum   Hệ thống danh tiếng blockchain

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Hệ thống danh tiếng blockchain") OR contains(method, "Smart contract  Solidity Ethereum   Hệ thống danh tiếng blockchain")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Hệ thống danh tiếng blockchain") OR contains(method, "Smart contract  Solidity Ethereum   Hệ thống danh tiếng blockchain")
GROUP BY year_category
```
