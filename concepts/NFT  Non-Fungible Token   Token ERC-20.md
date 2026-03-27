# NFT  Non-Fungible Token   Token ERC-20

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "NFT  Non-Fungible Token   Token ERC-20") OR contains(method, "NFT  Non-Fungible Token   Token ERC-20")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "NFT  Non-Fungible Token   Token ERC-20") OR contains(method, "NFT  Non-Fungible Token   Token ERC-20")
GROUP BY year_category
```
