# SAP S/4HANA Vendor Consignment (`K`) End-to-End Case Study: MM-FI Integration & `MRKO` Settlement

![SAP S/4HANA MM](https://img.shields.io/badge/SAP-S%2F4HANA%20MM-0070B8?style=flat-square&logo=sap)
![Integration](https://img.shields.io/badge/INTEGRATION-MM--FI%20%7C%20SPECIAL%20STOCK%20K-2E7D32?style=flat-square)
![Process](https://img.shields.io/badge/PROCESS-CONSIGNMENT%20%7C%20MRKO-EF6C00?style=flat-square)

## 1. Executive Summary & Business Scenario

This portfolio project documents an end-to-end **Vendor Consignment (`K`)** procurement workflow executed on **SAP S/4HANA (Plant `1010` / Company Code `1010` – Hamburg)**.

In a consignment process, the supplier owns the stock stored at the company's warehouse until it is withdrawn for production or transferred to own stock. This workflow covers the full lifecycle: **Consignment Purchasing Info Record (`ME13`)**, **Consignment Purchase Order (`ME23N` – Item Category `K`)**, **Goods Receipt into Vendor Consignment Stock (`MIGO 101`)**, **Transfer Posting to Own Stock (`MIGO 411 K`)**, **Automated Consignment Settlement (`MRKO`)**, and **balanced FI Accounting reconciliation (`FB03`)**.

---

## 2. End-to-End Process Architecture & T-Code Map

| Phase | Process Step | SAP T-Code / Movement | Key Configuration & Operational Output |
| :--- | :--- | :--- | :--- |
| **1. Sourcing** | Consignment Info Record | `ME13` | Linked supplier `1000008` (*ANADOLU CELIK VE METAL SAN. A.S.*) and material `640` (**Info Record `5300005033`**). |
| **2. Ordering** | Consignment PO | `ME23N` | Created **PO `4500000194`** (`Item Category K`, **50 PC**, no net price per consignment logic). |
| **3. Receipt** | Goods Receipt (Consignment) | `MIGO` (`101`) | Received **50 PC** of Material `640` into Plant `1010` / Storage Location `0001` (*Document is O.K.*). |
| **4. Withdrawal** | Transfer to Own Stock | `MIGO` (`411 K`) | Transferred **20 PC** from **Special Stock `K`** (*Supplier Consignment*) to own unrestricted stock (**Doc `4900006819`**). |
| **5. Settlement** | Consignment Settlement | `MRKO` | Settled **20 PC** withdrawal for **`1,900.00 EUR`** net, automatically creating **FI Doc `5100000043`**. |
| **6. Finance** | FI Reconciliation | `FB03` | Audited **Accounting Document `5100000043`** (`Vendor 31 / GR-IR Consi 40 / VST 40`). |

---

## 3. Key Master Data & Document Trace

| Object / Document | Value / ID | Description |
| :--- | :--- | :--- |
| **Plant / Company Code** | `1010` | Hamburg / Company Code `1010` |
| **Consignment Supplier** | `1000008` | ANADOLU CELIK VE METAL SAN. A.S. |
| **Material** | `640` | ST37 SOGUK CESME CELIK MIL (20mm) |
| **Info Record** | `5300005033` | Consignment Info Record (`640` / `1000008`) |
| **Purchase Order (PO)** | `4500000194` | Item Category `K` (`50 PC`, Delivery Date: `14.12.2026`) |
| **Transfer Posting Doc** | `4900006819` | Movement `411 K` (`20 PC` → Own Unrestricted Stock) |
| **Settlement Net Amount** | `1,900.00 EUR` | Settled via `MRKO` (`20 PC`, Tax Code `V1` 19% = `361.00 EUR`) |
| **FI Accounting Doc** | `5100000043` | Balanced G/L Posting (`2,261.00 EUR` gross) |

---

## 4. Step-by-Step Execution & System Proof

### 1. Consignment Info Record (`ME13`)
Maintained Consignment Purchasing Info Record **`5300005033`** linking vendor **`1000008 ANADOLU CELIK VE METAL SAN. A.S.`** and material **`640`** (*ST37 SOGUK CESME CELIK MIL 20mm*).

![ME13 Consignment Info Record](01_ME13_Consignment_InfoRecord_5300005033.jpg)

### 2. Consignment Purchase Order (`ME23N`)
Created Standard PO **`4500000194`** with **Item Category `K`** (*Consignment*), quantity **50 PC**, Plant `1010` (*Hamburg*). As required in SAP Consignment, the net price field remains blank in the PO and pricing is retrieved automatically from the Info Record during settlement.

![ME23N Consignment PO](02_ME23N_Consignment_PO_4500000194.jpg)

### 3. Goods Receipt into Consignment Stock (`MIGO 101`)
Executed Goods Receipt (`Movement Type 101`) against **PO `4500000194`** for **50 PC** of Material `640` (*Document is O.K.*). No FI accounting document is generated at this stage because ownership still belongs to the supplier.

![MIGO Goods Receipt 101](03_MIGO_GR_101_4500000194.jpg)

### 4. Transfer Posting from Consignment to Own Stock (`MIGO 411 K`)
Transferred **20 PC** of Material `640` from **Special Stock `K`** (*Supplier Consignment*, vendor `1000008`) to own unrestricted-use stock within Plant `1010` / Storage Location `0001` (`TP consgnmt to own 411`).

![MIGO Transfer Posting 411 K](04_MIGO_Transfer_411K_20PC.jpg)

### 5. Automated Consignment Settlement (`MRKO`)
Executed `MRKO` (*Consignment and Pipeline Settlement*) for **Material Document `4900006819`** (**20 PC**), settling **`1,900.00 EUR`** net and generating **FI Document `5100000043`**.

![MRKO Settlement Log](05_MRKO_Settlement_4900006819.jpg)

### 6. FI Accounting Document Reconciliation (`FB03`)
Audited **Accounting Document `5100000043`** confirming balanced G/L postings:
* **Credit (`31`):** Vendor `1000008` (*ANADOLU CELIK VE ME...*) — **`2,261.00- EUR`**
* **Debit (`40`):** `21110000` (*GR/IR Consi/Pipeline*) — **`1,900.00 EUR`**
* **Debit (`40`):** `12600000` (*Input Tax VST*, `V1`) — **`361.00 EUR`**

![FB03 FI Document 5100000043](06_FB03_FI_Doc_5100000043.jpg)
