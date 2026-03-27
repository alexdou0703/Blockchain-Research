# IPFS  phân tán file   DApp  Decentralized Application

## Papers liên quan
```dataview
TABLE year, method, complexity, research_gap, url AS "Link"
FROM "papers"
WHERE contains(tags, "IPFS  phân tán file   DApp  Decentralized Application") OR contains(method, "IPFS  phân tán file   DApp  Decentralized Application")
SORT year DESC
```

## Thống kê
```dataview
TABLE length(rows) AS "Tổng papers"
FROM "papers"
WHERE contains(tags, "IPFS  phân tán file   DApp  Decentralized Application") OR contains(method, "IPFS  phân tán file   DApp  Decentralized Application")
GROUP BY year_category
```
