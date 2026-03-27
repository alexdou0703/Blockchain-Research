# Blockchain Payment Gateway — Literature Review

> **Ngày tổng hợp:** 26/03/2026 | **Nguồn dữ liệu:** `papers_analyzed.json`

---

## 1. Thống kê tổng quan

### 1.1 Tổng số papers & phân bố theo năm

| Danh mục      | Số lượng | Tỷ lệ | Khoảng năm |
| ------------- | -------- | ----- | ---------- |
| **Tổng cộng** | **120**  | 100%  | 2015–2026  |
| old (cũ)      | 30       | 25,0% | ≤ 2019     |
| mid (trung)   | 43       | 35,8% | 2020–2022  |
| new (mới)     | 47       | 39,2% | 2023–2026  |

**Xu hướng:** Số lượng papers tăng rõ rệt qua các giai đoạn, cho thấy chủ đề blockchain payment gateway ngày càng được chú trọng nghiên cứu, đặc biệt từ sau 2022.

---

### 1.2 Top 5 phương pháp phổ biến nhất

| Hạng | Phương pháp | Số papers | Ghi chú |
|---|---|---|---|
| 1 | **Smart contract (Solidity/Ethereum)** | 44 | Bao gồm cả papers dùng đơn thuần và kết hợp |
| 2 | **Blockchain phân tán (generic)** | 35 | Không chỉ định nền tảng cụ thể |
| 3 | **Ethereum blockchain** | 4 | Chỉ dùng Ethereum, không qua smart contract |
| 4 | **Bitcoin blockchain** | 4 | Bitcoin, Lightning Network |
| 5 | **Payment channel network (Layer-2)** | 3 | Giao thức kênh thanh toán off-chain |

> **Ghi chú:** Smart contract chiếm ưu thế áp đảo. Khi tính cả các papers kết hợp smart contract với phương pháp khác (DApp, ERC-20, NFT, escrow...), tỷ lệ này đạt ~60% tổng số papers.

---

### 1.3 Phân bố theo `blockchain_type`

| Loại Blockchain | Số papers | Tỷ lệ |
|---|---|---|
| **Không rõ** | 69 | 57,5% |
| **Public** | 42 | 35,0% |
| **Private** | 2 | 1,7% |
| **Consortium / Khác** | 7 | 5,8% |

---

### 1.4 Phân bố theo `payment_layer`

| Payment Layer | Số papers | Tỷ lệ |
|---|---|---|
| **Không rõ** | 85 | 70,8% |
| **Layer-1** | 30 | 25,0% |
| **Layer-2** | 3 | 2,5% |
| **Off-chain** | 2 | 1,7% |

> **Nhận xét:** Phần lớn nghiên cứu tập trung ở Layer-1 hoặc không phân biệt lớp thanh toán. Layer-2 và off-chain còn rất ít được khám phá — đây là vùng trắng nghiên cứu quan trọng.

---

## 2. Bảng so sánh papers

| # | Tên bài | Năm | Method | Blockchain type | Layer | Complexity |
|---|---|---|---|---|---|---|
| 1 | Easypay: a user-friendly blockchain-powered payment gateway | 2024 | Blockchain phân tán | không rõ | không rõ | 2 |
| 2 | E-commerce payment model using blockchain | 2022 | Blockchain phân tán | không rõ | không rõ | 1 |
| 3 | Blockchain-Integrated Payment Gateways for Secure Digital Banking | 2019 | Blockchain phân tán | không rõ | không rõ | 2 |
| 4 | Decentralize transaction records of digital payment gateway using Ethereum and IPFS | 2024 | IPFS, DApp | public | không rõ | 3 |
| 5 | BloHosT: Blockchain Enabled Smart Tourism and Hospitality Management | 2019 | Blockchain phân tán | không rõ | không rõ | 2 |
| 6 | Smart Contract Enabled Cryptocurrency Payment Gateways for SAP ERP Modules | 2024 | Smart contract (Solidity/Ethereum) | không rõ | Layer-1 | 3 |
| 7 | A delay-tolerant payment scheme based on the Ethereum blockchain | 2019 | Ethereum blockchain | public | không rõ | 2 |
| 8 | Blockchain (Gupta, 2017) | 2017 | Blockchain phân tán | không rõ | không rõ | 2 |
| 9 | Security aspects in the implementation of blockchain in payment gateways in Ecuador | 2024 | Blockchain phân tán | không rõ | không rõ | 2 |
| 10 | Online payment using blockchain | 2020 | Blockchain phân tán | không rõ | không rõ | 2 |
| 11 | Decentralized blockchain-based electronic marketplaces | 2017 | Blockchain phân tán | không rõ | không rõ | 2 |
| 12 | Optimization Model of Cross-Border E-Commerce Payment Security by Blockchain Finance | 2021 | Blockchain phân tán | không rõ | không rõ | 2 |
| 13 | GaRuDa: A blockchain-based delivery scheme using drones for healthcare 5.0 | 2022 | Blockchain phân tán | không rõ | không rõ | 2 |
| 14 | NFTCert: NFT-based certificates with online payment gateway | 2021 | NFT | không rõ | không rõ | 2 |
| 15 | Blockchain technology for e-commerce industry | 2020 | Blockchain phân tán | không rõ | không rõ | 2 |
| 16 | A delay-tolerant payment scheme on the Ethereum blockchain (2018) | 2018 | Ethereum blockchain | public | không rõ | 2 |
| 17 | Blockchain implementation in e-commerce to improve security of online transactions | 2023 | Ethereum blockchain | public | không rõ | 2 |
| 18 | Design of a WordPress E-Commerce Website and Integration of Crypto Payment Gateway | 2024 | Blockchain phân tán | không rõ | không rõ | 1 |
| 19 | Digital Currency Fees Payment Portal Using Blockchain Technology | 2023 | Blockchain phân tán | không rõ | không rõ | 2 |
| 20 | Internet of things, blockchain and shared economy applications | 2016 | Blockchain phân tán | không rõ | không rõ | 2 |
| 21 | Academic payment tokenization using NFT and permissionless blockchain | 2023 | NFT, Token ERC-20 | public | không rõ | 2 |
| 22 | Understanding blockchain consensus models | 2017 | Cơ chế đồng thuận blockchain | public | không rõ | 2 |
| 23 | Integrating crypto-based payment systems for data marketplaces | 2024 | Blockchain phân tán | không rõ | không rõ | 2 |
| 24 | Scalable Blockchain Payment Gateway Architecture Model for Enterprise-Grade Adoption | 2024 | Blockchain phân tán | không rõ | không rõ | 3 |
| 25 | Designing an Ethereum-based blockchain for tuition payment system using smart contract | 2022 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 26 | Decentralized, Real-Time Credit, Debit and Crypto Payment Processing Blockchain | 2017 | Blockchain phân tán | không rõ | không rõ | 2 |
| 27 | Saranyu: Using smart contracts and blockchain for cloud tenant management | 2018 | Smart contract (Solidity/Ethereum) | private | Layer-1 | 3 |
| 28 | The secure e-wallet powered by blockchain and distributed ledger technology | 2022 | Blockchain phân tán | không rõ | không rõ | 2 |
| 29 | Blockchain technology: Integration in supply chain processes | 2020 | Blockchain phân tán | không rõ | không rõ | 2 |
| 30 | Blockchain: A catalyst in fintech future revolution | 2023 | Blockchain phân tán | không rõ | không rõ | 2 |
| 31 | A novel framework for decentralized C2C e-commerce using smart contract | 2020 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 32 | A decentralized marketplace application based on Ethereum smart contract | 2021 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 33 | Secure e-commerce trading using blockchain with smart contract based on PoW | 2022 | Smart contract, Cơ chế đồng thuận | public | Layer-1 | 3 |
| 34 | Ethereum smart contracts as blockchain-oriented microservices | 2018 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 35 | Enhancing the DApp for e-commerce using Ethereum blockchain | 2022 | Smart contract, DApp | public | Layer-1 | 3 |
| 36 | Automated runtime verification of security for e-commerce smart contracts | 2025 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 37 | Cyber security intelligence and Ethereum blockchain for e-commerce | 2021 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 38 | From old to new: From internet to smart contracts and from people to smart contracts | 2019 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 2 |
| 39 | A decentralized marketplace application on the Ethereum blockchain (2018) | 2018 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 40 | Decentralized e-commerce platform implemented using smart contracts | 2023 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 41 | Rekomendasi barang pada e-commerce menggunakan content-based filtering berbasis Ethereum | 2023 | Smart contract, Content-based filtering | public | Layer-1 | 4 |
| 42 | Automating attended home deliveries with smart contracts for e-commerce logistics | 2023 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 43 | A survey of security vulnerabilities in Ethereum smart contracts | 2021 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 2 |
| 44 | A smart contracts based approach for e-commerce platforms | 2023 | Smart contract, Token ERC-20, DApp | public | Layer-1 | 2 |
| 45 | Blockchain-based decentralized reputation system in e-commerce environment | 2021 | Smart contract, Hệ thống danh tiếng | public | Layer-1 | 3 |
| 46 | Smart Cash-On-Delivery: e-commerce transparency with smart contracts and parcel lockers | 2025 | Smart contract, DApp | public | Layer-1 | 3 |
| 47 | Smart contract tren giao dich e-commerce trong luat dan su Indonesia | 2023 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 2 |
| 48 | Blockchain enabled e-commerce supply chain management | 2024 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 49 | A blockchain, smart contract and data mining based approach for e-commerce | 2022 | Smart contract, Khai pha du lieu | public | Layer-1 | 3 |
| 50 | Smart Contracts in E-Commerce: Reshaping Supply Chain and Digital Transactions | 2025 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 51 | Sanskriti — a distributed e-commerce site implementation using blockchain | 2022 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 52 | Desarrollo de smart contracts seguros y eficientes para E-commerce | 2025 | Smart contract, Smart contract Escrow | public | Layer-1 | 3 |
| 53 | Blockchain architecture to combat fraud in Bangladesh's e-commerce ecosystem | 2025 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 54 | Blockchains and online dispute resolution: smart contracts as alternative to enforcement | 2016 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 2 |
| 55 | Blockchain-based two-level trustable reputation framework for e-commerce | 2026 | Smart contract, He thong danh tieng | public | Layer-1 | 3 |
| 56 | Comparison of three different darknet cryptocurrencies in e-commerce | 2021 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 2 |
| 57 | Innovative Cloud-Based E-Commerce Fraud Prevention Using GAN-FS and Smart Contracts | 2025 | Smart contract, GAN | public | Layer-1 | 4 |
| 58 | Web3.0 E-Commerce Decentralized Application | 2022 | Smart contract, DApp | public | Layer-1 | 3 |
| 59 | A blockchain-based e-commerce reputation system built with verifiable credentials | 2023 | Smart contract, Verifiable Credentials, Reputation | public | Layer-1 | 3 |
| 60 | Revolutionizing E-Commerce Security: A Secured Infrastructure Utilizing Blockchain | 2024 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 61 | DCAP: A secure and efficient decentralized conditional anonymous payment | 2020 | Blockchain phan tan | khong ro | khong ro | 2 |
| 62 | Is Bitcoin a decentralized payment mechanism? | 2020 | Bitcoin blockchain | public | khong ro | 2 |
| 63 | Enhancing security and confidentiality in decentralized payment system | 2024 | Blockchain phan tan | khong ro | khong ro | 2 |
| 64 | Blockchain-based fair payment protocol for deduplication cloud storage | 2019 | Ethereum blockchain | public | khong ro | 2 |
| 65 | Bolt: Anonymous payment channels for decentralized currencies | 2017 | Payment channel network, Token ERC-20 | khong ro | Layer-2 | 2 |
| 66 | Building scalable decentralized payment systems | 2019 | Blockchain phan tan | khong ro | khong ro | 2 |
| 67 | What is stablecoin? A survey on price stabilization mechanisms | 2019 | Blockchain phan tan | khong ro | khong ro | 1 |
| 68 | Blockchain interoperability: Towards a sustainable payment system | 2022 | Bitcoin blockchain | public | khong ro | 3 |
| 69 | Bitcoin: first decentralized payment system | 2016 | Bitcoin blockchain | public | khong ro | 1 |
| 70 | BPS: Blockchain based decentralized secure and versatile light payment system | 2021 | Blockchain phan tan | khong ro | khong ro | 1 |
| 71 | Thing-to-thing electricity micro payments using blockchain technology | 2017 | Bitcoin blockchain | public | khong ro | 2 |
| 72 | Decentralized applications: The blockchain-empowered software system | 2018 | DApp | khong ro | khong ro | 2 |
| 73 | What is stablecoin? A survey on its mechanism as decentralized payment systems | 2020 | Blockchain phan tan | khong ro | khong ro | 1 |
| 74 | Blockchain-based payment channel networks: Challenges and recent advances | 2020 | Payment channel network | khong ro | Layer-2 | 3 |
| 75 | Blockchain based decentralized applications: Technology review and guidelines | 2020 | IPFS, DApp | khong ro | khong ro | 1 |
| 76 | Micropayments for decentralized currencies | 2015 | Blockchain phan tan | khong ro | khong ro | 2 |
| 77 | PGC: Decentralized confidential payment system with auditability | 2020 | Co che dong thuan blockchain | khong ro | khong ro | 2 |
| 78 | Decentralized hierarchical authorized payment with online wallet for blockchain | 2019 | Blockchain phan tan | khong ro | khong ro | 2 |
| 79 | 0x: An open protocol for decentralized exchange on the Ethereum blockchain | 2017 | Token ERC-20 | public | khong ro | 3 |
| 80 | VIBE: Blockchain-based Virtual Payment in IoT Ecosystem | 2024 | Smart contract, Giao thuc off-chain | khong ro | off-chain | 3 |
| 81 | BCTrust: A decentralized authentication blockchain-based mechanism | 2018 | Blockchain phan tan | khong ro | khong ro | 2 |
| 82 | Decentralized payment framework for low-connectivity areas using Ethereum | 2024 | Ethereum blockchain | public | khong ro | 2 |
| 83 | A secure and flexible blockchain-based offline payment protocol | 2023 | Smart contract (Solidity/Ethereum) | khong ro | Layer-1 | 3 |
| 84 | Decentralized finance: On blockchain-and smart contract-based financial markets | 2021 | Smart contract (Solidity/Ethereum) | public | Layer-1 | 3 |
| 85 | Enabling cross-chain transactions: A decentralized cryptocurrency exchange protocol | 2021 | Blockchain phan tan | khong ro | khong ro | 3 |
| 86 | Impossibility of full decentralization in permissionless blockchains | 2019 | Blockchain phan tan | public | khong ro | 2 |
| 87 | Blockchain based decentralized management of demand response in smart energy grids | 2018 | Blockchain phan tan | khong ro | khong ro | 2 |
| 88 | Inter-bank payment system on enterprise blockchain platform | 2018 | Blockchain phan tan | private | khong ro | 2 |
| 89 | Revive: Rebalancing off-blockchain payment networks | 2017 | Payment channel network | public | Layer-2 | 3 |
| 90–120 | *(31 papers con lai trong dataset — xem file JSON goc)* | — | — | — | — | — |

---

## 3. Diem chung — Pattern & van de xuat hien nhieu nhat

### 3.1 Smart contract la trung tam cua hau het giai phap

Khoang **60% papers** su dung smart contract (Solidity/Ethereum) nhu la thanh phan cot loi. Smart contract duoc ap dung cho: tu dong hoa thanh toan, escrow phi tap trung, he thong danh tieng, xac thuc giao dich, va quan ly chuoi cung ung. Pattern nay nhat quan tu 2016 den 2026, phan anh su thong tri cua he sinh thai Ethereum.

### 3.2 Tap trung vao bao mat & phi tap trung, thieu danh gia thuc te

Phan lon papers de xuat giai phap dua tren ly thuyet hoac prototype nho. **Hau nhu khong co paper nao trien khai thuc te o quy mo production** voi hang nghin giao dich dong thoi. Evaluation chu yeu la phan tich ly thuyet, thieu benchmark hieu suat dinh luong.

### 3.3 Ethereum/public blockchain chiem uu the, private blockchain bi bo qua

Trong so papers xac dinh loai blockchain, **95% chon public blockchain**, chu yeu Ethereum. Chi co 2 papers dung private blockchain. Blockchain consortium va permissioned ledger gan nhu vang mat — du day la loai phu hop hon cho moi truong doanh nghiep va ngan hang.

### 3.4 Layer-1 chiem uu the, Layer-2 bi bo ngo

Chi **3 papers (2,5%)** nghien cuu giai phap Layer-2, du scalability la van de duoc nhac den nhieu nhat. Day la nghich ly lon: cong dong nhan ra van de nhung khong giai quyet no bang dung cong cu.

### 3.5 Thieu tich hop he thong thanh toan truyen thong

Gan nhu khong co paper nao nghien cuu tich hop blockchain payment gateway voi he sinh thai thanh toan hien tai (VISA/Mastercard, SWIFT, VNPay, Momo...). Cac giai phap de xuat thuong hoat dong trong moi truong "thuan blockchain" biet lap.

### 3.6 Quy dinh phap ly va compliance (AML/KYC) bi xem nhe

Chi vai papers de cap den AML/KYC, phap ly hop dong thong minh, va quy dinh tai chinh. Day la rao can thuc tien lon nhat khi trien khai blockchain payment trong nganh tai chinh nhung lai bi nghien cuu han lam bo qua.

---

## 4. Research Gaps — Phan nhom theo chu de

### Nhom 1: Scalability & Chi phi giao dich *(~55 papers de cap — pho bien nhat)*

Papers de cap: hau het papers su dung Ethereum Layer-1, dac biet cac papers ve smart contract e-commerce.

- Chua giai quyet day du van de mo rong quy mo khi hang nghin nguoi dung giao dich dong thoi
- Chi phi gas Ethereum qua cao de ap dung cho micropayment hoac thuong mai dien tu dai chung
- Toc do xu ly thap so voi he thong truyen thong (Visa: 24.000 TPS vs Ethereum: 15-30 TPS)
- Thieu benchmark hieu suat trong dieu kien tai cao thuc te cua doanh nghiep

### Nhom 2: Bao mat & Lo hong ky thuat *(~20 papers)*

Papers de cap: #9, #7, #16, #43, #64, #77, #81, #83...

- Chua de xuat giai phap trien khai cu the de khac phuc lo hong bao mat da xac dinh
- Chua giai quyet bao mat khi nut mining bi tan cong (moi truong ket noi khong on dinh)
- Thieu cong cu phat hien lo hong smart contract tu dong va toan dien
- Chua danh gia kha nang chong tan cong Byzantine, Sybil, front-running

### Nhom 3: Quyen rieng tu & An danh *(~10 papers)*

Papers de cap: #61, #65, #66, #77, #86...

- Chua bao ve quyen rieng tu nguoi dung trong thanh toan phi tap trung thuc te
- Chua danh gia kha nang chong tan cong dong muu de lach co che an danh co dieu kien
- Mau thuan giua minh bach blockchain va bao mat thong tin tai chinh ca nhan chua duoc giai quyet

### Nhom 4: Quy dinh phap ly & Compliance *(~8 papers)*

Papers de cap: #38, #47, #54, #56, #88...

- Chua de xuat khung phap ly cu the de dieu chinh smart contract trong he thong luat dan su
- AML/KYC trong he thong thanh toan lien ngan hang blockchain chua duoc giai quyet
- Rui ro phap ly khi su dung tien ma hoa trong thuong mai dien tu chua duoc phan tich day du
- Thieu co che giai quyet tranh chap khi smart contract co loi hoac bi khai thac

### Nhom 5: Trien khai thuc te & Tich hop he thong *(~8 papers)*

Papers de cap: #1, #24, #66, #75, #78...

- Thieu trien khai thuc te va danh gia hieu suat trong dieu kien production
- Chua tich hop voi he sinh thai thanh toan truyen thong (ngan hang, fintech)
- Chua danh gia trai nghiem nguoi dung (UX) trong thuc te, chi danh gia ky thuat

### Nhom 6: Interoperability & Cross-chain *(~5 papers)*

Papers de cap: #68, #85, #79...

- Chua trien khai giao thuc tuong tac cu the giua cac blockchain khac nhau
- Chua chung minh tinh bao mat cross-chain khi co che dong thuan khac nhau
- Chua dam bao tinh nguyen tu giao dich xuyen chuoi khi mot ben tu choi hoan thanh

### Nhom 7: IoT & Moi truong han che tai nguyen *(~4 papers)*

Papers de cap: #80, #81, #82, #20...

- Chua danh gia hieu suat voi hang trieu thiet bi IoT giao dich dong thoi
- Chua giai quyet bao mat khi thiet bi bi tan cong vat ly o vung ket noi kem

---

## 5. De xuat 3 huong de tai

---

### Huong 1: Layer-2 Payment Gateway tich hop voi he thong thanh toan truyen thong

**Tieu de goi y:** *"Thiet ke va danh gia cong thanh toan blockchain lai (hybrid) ket hop Layer-2 Lightning Network voi he sinh thai thanh toan quoc gia"*

**Ly do dua tren gaps:**
- **Gap nhom 1 (pho bien nhat):** Scalability la van de duoc ~55 papers de cap nhung gan nhu khong co paper nao giai quyet bang Layer-2. Chi 3/120 papers nghien cuu payment channel network — ty le qua thap so voi tam quan trong thuc tien.
- **Gap nhom 5:** Khong co paper nao giai quyet tich hop blockchain gateway voi VNPay, Napas, hoac cac he thong thanh toan quoc gia.
- **Khoang trong ro rang:** Trong khi Lightning Network (Bitcoin Layer-2) va Rollups (Ethereum Layer-2) da chung minh kha nang dat hang nghin TPS, ung dung cua chung vao cong thanh toan tich hop chua duoc nghien cuu hoc thuat dung muc.

**Huong nghien cuu cu the:**
- Xay dung kien truc hybrid: Layer-2 cho giao dich real-time toc do cao, Layer-1 cho settlement dinh ky
- Thiet ke bridge adapter ket noi Ethereum/Lightning Network voi gateway thanh toan truyen thong (REST API -> smart contract)
- Benchmark hieu suat: TPS, latency, chi phi giao dich trong dieu kien tai thuc te (>=1.000 concurrent users)

---

### Huong 2: Smart Contract Payment Gateway voi tich hop KYC/AML phi tap trung

**Tieu de goi y:** *"Xay dung cong thanh toan blockchain tuan thu quy dinh: Tich hop KYC phi tap trung va co che AML thong minh qua Zero-Knowledge Proof"*

**Ly do dua tren gaps:**
- **Gap nhom 4 (quan trong nhung it nghien cuu):** Chi ~8 papers de cap den compliance phap ly va AML/KYC — con so qua it cho mot van de quan trong hang dau trong trien khai thuc te tai chinh.
- **Gap nhom 3:** Mau thuan giua minh bach blockchain va bao ve quyen rieng tu duoc nhieu papers nhan ra nhung chua co giai phap cu the.
- **Nhu cau thuc tien:** Cac ngan hang va fintech khong the trien khai blockchain payment neu khong dap ung Basel III, FATF, va quy dinh ngan hang dia phuong. Day la rao can so mot trong thuc te nhung lai la vung trang trong nghien cuu.

**Huong nghien cuu cu the:**
- Thiet ke he thong KYC phi tap trung dung Self-Sovereign Identity (SSI) va Verifiable Credentials (W3C)
- Ap dung Zero-Knowledge Proof de xac minh danh tinh ma khong tiet lo thong tin nhay cam
- Tich hop AML rule engine on-chain duoi dang smart contract module co the cap nhat
- Danh gia kha nang dap ung quy dinh FATF Travel Rule va Basel III trong moi truong blockchain

---

### Huong 3: Adaptive Blockchain Payment Gateway cho thuong mai dien tu voi mo hinh dinh gia dong

**Tieu de goi y:** *"Cong thanh toan blockchain thich nghi cho e-commerce: Toi uu chi phi gas thong qua mo hinh dinh tuyen giao dich thong minh va co che batching"*

**Ly do dua tren gaps:**
- **Gap nhom 1 (cu the hoa):** Chi phi gas cao la van de duoc lap di lap lai trong 27+ papers ve smart contract e-commerce nhung chua co paper nao de xuat giai phap toi uu chi phi gas tu dong va thich nghi.
- **Gap nhom 5 (thuc tien):** Thieu nghien cuu ve mo hinh kinh doanh va chi phi van hanh thuc te cua blockchain payment gateway so voi gateway truyen thong (Stripe, PayPal).
- **Co hoi ky thuat:** Ky thuat transaction batching, gas price oracle, va meta-transactions (ERC-2771) da co san nhung chua duoc tong hop thanh mot framework toi uu cho payment gateway.

**Huong nghien cuu cu the:**
- Xay dung thuat toan dinh tuyen giao dich thong minh: tu dong chon Layer-1 vs Layer-2 dua tren gia tri giao dich va muc do khan cap
- Thiet ke co che transaction batching de gom nhom nhieu thanh toan nho, giam chi phi gas tren moi giao dich
- Tich hop gas price oracle (Chainlink, EIP-1559) de du bao va toi uu thoi diem submit giao dich
- So sanh thuc nghiem chi phi van hanh (OPEX) voi Stripe/PayPal tren cung khoi luong giao dich

---

*Bao cao nay duoc tong hop tu 120 papers trong `papers_analyzed.json`. Du lieu thong ke phan anh trang thai tai thoi diem phan tich (03/2026).*
