## 內建 Tokenized 晶片的 IoT 硬體

* 讓 IoT 裝置在去中心化網路內，擁有唯一且安全的身份識別 Token
* 資料無法被偽造

## P2P 私網

* 具有 Tokenized 晶片的 IoT 裝置，能透過 P2P 的網路結構通訊，形成環狀結構
* 採用 MIT Chord 演算法，作為節點查詢（Lookup）與數據所屬節點（Successor Node）位置的演算法，其 Lookup 複雜度儘有 O(logN/2)

## Web of Things

* 將去中心化的物聯網路，透過實現 W3C 的標準 WoT 來管理資源，如同 HTTP/WEB  的協定，讓底層的物聯網資源可以輕易被存取

## PPKI

* 共識機制，採用 PPKI 技術，無須 PKI 與 CA 身份憑證
* 透過混合鏈來運作共識算法；礦場在 Big blockchain 中運作，協助裝置組成的 Little blockhain 產生區塊與驗證區塊

## Pool

* AI算力池，礦場可以同時支持共識挖礦與AI算力挖礦，讓AI算力池計算出「推論引擎」可以推送到裝置的Edge AI 讓其更有智慧；在此是 Data Flow思想的核心，也是未來物聯網與人工智能的計算模型

## Dapps

* 智能合約（Dapp），採用 JavaScript 方式編寫
* Flowchain 提供 SDK

## Storage

* Storage 採用 IPFS 當作去中心化的儲存體

## Security

* 安全性的議題會等到上線之後，持續的精進