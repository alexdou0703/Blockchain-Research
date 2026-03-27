# NFT  Non-Fungible Token

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "NFT  Non-Fungible Token") OR contains(method, "NFT  Non-Fungible Token")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "NFT  Non-Fungible Token") OR contains(method, "NFT  Non-Fungible Token")
GROUP BY year_category
```
