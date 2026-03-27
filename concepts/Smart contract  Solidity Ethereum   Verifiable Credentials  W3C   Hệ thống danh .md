# Smart contract  Solidity Ethereum   Verifiable Credentials  W3C   Hệ thống danh 

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Verifiable Credentials  W3C   Hệ thống danh ") OR contains(method, "Smart contract  Solidity Ethereum   Verifiable Credentials  W3C   Hệ thống danh ")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "Smart contract  Solidity Ethereum   Verifiable Credentials  W3C   Hệ thống danh ") OR contains(method, "Smart contract  Solidity Ethereum   Verifiable Credentials  W3C   Hệ thống danh ")
GROUP BY year_category
```
