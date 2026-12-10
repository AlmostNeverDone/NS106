# Creating a Certificate Authority for Web Server Security

建立用於 Web Server 安全性的憑證授權中心

<br/>

---------

<h2>Outline｜專題簡介</h2>

This project builds a private Certificate Authority (CA) with the OpenSSL toolkit as the foundation for securing a web server with HTTPS.

本專題使用 OpenSSL 工具建立私有憑證授權中心 (CA)，作為後續以 HTTPS 保護 Web Server 的基礎。

A dedicated RSA key pair and a self-signed X.509 root certificate were created for the CA. The OpenSSL CA directory structure, certificate database and serial file were then prepared, and the CA signing policy was configured to define which identity fields a certificate request must match or supply.

本實作為 CA 建立專用的 RSA 金鑰與自簽 X.509 根憑證，接著準備 OpenSSL CA 目錄結構、憑證資料庫與序號檔，並設定 CA 簽署政策，定義憑證請求中哪些身分欄位必須相符或必須提供。

The CA prepared here is later used to issue the Apache server certificate, establish client trust and analyse HTTPS traffic in the follow-up project.

此處建立的 CA 將於後續專題中用於簽發 Apache 伺服器憑證、建立用戶端信任，並分析 HTTPS 流量。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Generate an RSA key pair for a Certificate Authority with OpenSSL<br/>
使用 OpenSSL 產生憑證授權中心的 RSA 金鑰

* Create a self-signed X.509 root certificate and define its identity information<br/>
建立自簽 X.509 根憑證並設定其身分資訊

* Prepare the OpenSSL CA directory structure, certificate database and serial file<br/>
建立 OpenSSL CA 目錄結構、憑證資料庫與序號檔

* Separate the CA private key from the CA certificate in a dedicated private directory<br/>
將 CA 私鑰與 CA 憑證分開，存放於專用的 private 目錄

* Configure the CA signing policy for certificate signing requests (CSR)<br/>
設定 CA 處理憑證簽署請求 (CSR) 時的簽署政策

* Understand how a private CA forms the root of trust for HTTPS<br/>
理解私有 CA 如何成為 HTTPS 的信任根源

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>

| Category 分類 | Tools / Concepts 工具 / 概念 |
| ------------- | ---------------------------- |
| Cryptographic Toolkit <br/>密碼學工具 | OpenSSL 1.0.1 |
| Key Generation <br/>金鑰產生 | `openssl genpkey`, RSA 2048-bit |
| Certificate Creation <br/>憑證建立 | `openssl req -x509`, X.509 self-signed certificate <br/>X.509 自簽憑證 |
| Certificate Identity <br/>憑證身分資訊 | Distinguished Name (DN), Common Name (CN) <br/>識別名稱、通用名稱 |
| CA Infrastructure <br/>CA 基礎架構 | `demoCA` directory, `index.txt`, `serial` <br/>demoCA 目錄、憑證資料庫、序號檔 |
| Certificate Revocation <br/>憑證撤銷 | Certificate Revocation List (CRL) directory <br/>憑證撤銷清單目錄 |
| Signing Policy <br/>簽署政策 | `policy_match` in `openssl.cnf` |
| Lab Environment <br/>實驗環境 | virtnet, VirtualBox |

<br/>

---------

<h2>Materials and Methods｜材料與方法</h2>

[Environment]

* Linux Debian 12 VM with VirtualBox nested VMs<br/>
帶有 VirtualBox 巢狀虛擬機的 Linux 虛擬機

* UniSQ Student VM Portal<br/>
UniSQ 學生用 VM

* virtnet Topology 102, node1 (Ubuntu 12.04 with OpenSSL 1.0.1)<br/>
virtnet 拓撲中的 node1

[Tasks]

* Generate the RSA Private Key for the CA<br/>
產生 CA 的 RSA 私鑰

* Create the Self-Signed CA Certificate<br/>
建立 CA 自簽憑證

* Set Up the OpenSSL CA Directory Structure<br/>
建立 OpenSSL CA 目錄結構

* Configure the Certificate Signing Policy<br/>
設定憑證簽署政策

<br/>

---------

<h2>Practice｜實踐</h2>

<p align="center">
<b>Task 1-1: Generate the RSA Private Key for the CA<br/> (產生 CA 的 RSA 私鑰)</b><br/>
<img src="https://i.imgur.com/KyBVhGu.jpeg" height="80%" width="80%" alt="Generate the RSA Private Key for the CA"/>
<br />
* Generated a 2048-bit RSA private key with public exponent 65537 as the CA signing key.<br/>
產生公開指數為 65537 的 2048 位元 RSA 私鑰，作為 CA 的簽署金鑰<br/>
<br />
<br />
<b>Task 1-2: Create the Self-Signed CA Certificate<br/> (建立 CA 自簽憑證)</b><br/>
<img src="https://i.imgur.com/Jy5x9Mg.jpeg" height="80%" width="80%" alt="Create the Self-Signed CA Certificate"/>
<br />
* Created a self-signed X.509 root certificate valid for 365 days, with the lab domain as its Common Name.<br/>
建立有效期 365 天的自簽 X.509 根憑證，並以實驗網域作為通用名稱 (CN)<br/>
<br />
<br />
<b>Task 2: Set Up the OpenSSL CA Directory Structure<br/> (建立 OpenSSL CA 目錄結構)</b><br/>
<img src="https://i.imgur.com/8181e21.jpeg" height="80%" width="80%" alt="OpenSSL CA Directory Structure"/>
<br />
* Prepared the certificate database and serial file, and moved the CA private key into a dedicated private directory.<br/>
建立憑證資料庫與序號檔，並將 CA 私鑰移入專用的 private 目錄<br/>
<br />
<br />
<b>Task 3: Configure the Certificate Signing Policy<br/> (設定憑證簽署政策)</b><br/>
<img src="https://i.imgur.com/2SOCXzE.jpeg" height="80%" width="80%" alt="Configure the Certificate Signing Policy"/>
<br />
* Required the country to match the CA and a Common Name to be supplied, while other identity fields are optional.<br/>
要求國家欄位必須與 CA 相符、必須提供通用名稱，其餘身分欄位則為選填<br/>
<br />
<br />

---------

<h2>Results｜專題結論</h2>

This project established a private Certificate Authority on node1 of the virtual network. A dedicated RSA key pair and a self-signed X.509 root certificate gave the CA its own cryptographic identity, which serves as the root of trust for every certificate it will later issue.

本專題在虛擬網路的 node1 上建立私有憑證授權中心。專用的 RSA 金鑰與自簽 X.509 根憑證賦予 CA 獨立的密碼學身分，作為日後所有由它簽發之憑證的信任根源。

The OpenSSL CA directory structure, certificate database and serial file prepared the CA to record and track issued certificates, while the CRL directory prepared it for future revocation. The signing policy defined the identity rules that incoming certificate signing requests must follow.

OpenSSL CA 目錄結構、憑證資料庫與序號檔，讓 CA 能夠記錄並追蹤已簽發的憑證；CRL 目錄則為日後的憑證撤銷預作準備。簽署政策定義了憑證簽署請求必須遵守的身分規則。

The scope of this project ends at CA preparation. Issuing the Apache server certificate, enabling HTTPS, establishing client trust in the CA and analysing the resulting traffic are covered in the follow-up project.

本專題的範圍到 CA 準備完成為止。簽發 Apache 伺服器憑證、啟用 HTTPS、讓用戶端信任此 CA，以及分析相關流量，將於後續專題中完成。

<br />
<br />

---------

<h2>Security Insight｜安全洞察</h2>

The CA private key is the most sensitive asset in the whole PKI. Anyone who obtains it can issue certificates that every trusting client will accept. In this lab, the key was created with default file permissions (`rw-rw-r--`), which means other members of its group could read it. Moving it into a `private` directory organises the files but does not restrict access by itself. In practice, the CA key should be restricted to its owner (for example `chmod 600`), and production CAs usually keep root keys offline or inside a hardware security module (HSM).

CA 私鑰是整個 PKI 中最敏感的資產，取得它的人可以簽發所有信任此 CA 的用戶端都會接受的憑證。本實驗中，金鑰以預設檔案權限 (`rw-rw-r--`) 建立，代表同群組的其他使用者也能讀取。將它移入 `private` 目錄只是整理檔案，本身並不會限制存取。實務上應將 CA 私鑰限制為僅擁有者可存取 (例如 `chmod 600`)，正式環境的根 CA 通常更會將私鑰離線保存，或放在硬體安全模組 (HSM) 中。

For convenience, this lab hosts the CA on the same node that will also run the web server. In a production environment, these roles should be separated, because a web server is exposed to external traffic and a compromise of that host would also expose the CA key.

為了實驗方便，本實驗將 CA 架設在之後也會執行 Web Server 的同一個節點上。在正式環境中，兩者應該分離，因為 Web Server 直接面對外部流量，一旦該主機遭入侵，CA 私鑰也會一併暴露。

The signing policy is a governance control as much as a technical setting. It decides which identity fields a certificate request must match or supply before the CA will sign it. Relaxing fields to `optional` makes the CA easier to use, but also weaker at enforcing identity consistency. In a real organisation, these rules should follow a documented process for verifying who is requesting a certificate.

簽署政策既是技術設定，也是一種治理控制。它決定憑證請求必須相符或必須提供哪些身分欄位，CA 才會簽署。將欄位放寬為 `optional` 讓 CA 更容易使用，但也削弱了它確保身分一致性的能力。在實際組織中，這些規則應該依循一套書面化的流程，用來驗證是誰在申請憑證。

<br />
<br />

---------

<h2>Reference｜參考</h2>

* [UniSQ] [CSC6370 - Network Security Management](https://handbook-guide.unisq.edu.au/course/2026/CSC6370)<br/>
* [OpenSSL] [openssl-genpkey](https://docs.openssl.org/master/man1/openssl-genpkey/)<br/>
* [OpenSSL] [openssl-req](https://docs.openssl.org/master/man1/openssl-req/)<br/>
* [OpenSSL] [openssl-ca](https://docs.openssl.org/master/man1/openssl-ca/)<br/>
* [Related Project] [Certificate Management and Automation with OpenSSL and Bash](https://github.com/AlmostNeverDone/SN104)<br/>
<br/>
