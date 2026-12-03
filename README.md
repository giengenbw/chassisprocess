<div align="center">
  <img src="docs/assets/chassis-process-house.svg" alt="Chassis Process House logo" width="132">

  # 底盘采购流程手册

  **从需求到结案的端到端流程标准**

  <sub>CHASSIS PROCUREMENT · PROCESS HOUSE</sub>

  <br>

  ![Language](https://img.shields.io/badge/语言-中文%20%7C%20Deutsch-315A78?style=for-the-badge)
  ![Process](https://img.shields.io/badge/流程-端到端-167D5A?style=for-the-badge)
  ![Docs](https://img.shields.io/badge/文档-Markdown-6B7280?style=for-the-badge)
  ![Version](https://img.shields.io/badge/版本-V10.2-8A5A2B?style=for-the-badge)
</div>

<p align="center">
  <a href="#中文">中文</a> · <a href="#deutsch">Deutsch</a> · <a href="#流程目录">流程目录</a>
</p>

---

<a id="中文"></a>

## 中文

本仓库是底盘采购全生命周期的流程入口，覆盖从项目需求、询价与预算，到 SAP 下单、交期管控、到货质量、注册归档和结案改进。流程按模块拆分，便于快速查阅、职责协同和受控维护。

每个流程模块均按“中文完整在前、德文完整在后”的顺序编排；流程图、治理表格和检查清单也提供对应德文版本。

### 流程全景

```mermaid
graph LR
    A["需求与询价"] --> B["中标后准备"] --> C["SAP采购订单"] --> D["审批与正式订单"] --> E["订单确认"] --> F["交期与变更管控"] --> G["到货与质量"] --> H["注册与归档"] --> I["结案与持续改进"]
```

### 流程目录

| 阶段 | 模块 | 流程范围 | 文档 |
|---|---|---|---|
| 架构 | 流程架构 | 生命周期、流程边界与角色协同 | [查看](docs/00_process-architecture.md) |
| 01 | 询价与预算 | 需求核对、供应商询价、报价评审与预算 | [查看](docs/01_inquiry-budget.md) |
| 02 | 中标后采购准备 | 技术基准确认、订购资料收集与审核 | [查看](docs/02_post-award-preparation.md) |
| 03 | SAP 采购订单 | BANF、ME21N、价格、交期、文本与附件 | [查看](docs/03_sap-purchase-order.md) |
| 04 | 审批与正式订单 | 订单复核、审批签署与正式发送 | [查看](docs/04_approval-order-release.md) |
| 05 | 订单确认 AB | 确认催收、条件审核与差异关闭 | [查看](docs/05_order-confirmation.md) |
| 06 | 交期与变更管控 | SOP、交付风险、配置变更与升级 | [查看](docs/06_delivery-change-control.md) |
| 07 | 到货、入库与质量 | 到货识别、系统登记、质量检查与放行 | [查看](docs/07_receipt-quality.md) |
| 08 | 注册文件与归档 | 注册文件、版本控制、档案和项目结案 | [查看](docs/08_registration-archiving.md) |
| 09 | 周期性管理 | 日常跟进、周度管控与月度复盘 | [查看](docs/09_periodic-management.md) |
| 10 | 质量门与结案 | 七个质量门、关键节点检查与闭环 | [查看](docs/10_quality-gates-closing.md) |
| 治理 | RACI 与 KPI | 职责矩阵、绩效指标与例外升级 | [查看](docs/11_governance-raci-kpi.md) |

### 使用与维护

1. 从流程目录选择当前采购阶段，按模块中的前置条件、责任角色和控制点执行。
2. 发现偏差时，依照模块中的升级路径处理，并保存审核和关闭证据。
3. 流程变更在对应模块维护；贡献规则见 [`CONTRIBUTING.md`](CONTRIBUTING.md)，变更记录见 [`CHANGELOG.md`](CHANGELOG.md)。
4. 修改 Mermaid 图后，在 GitHub 预览中检查渲染及流程准确性。

### 仓库结构

```text
.
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   ├── assets/
│   │   └── chassis-process-house.svg
│   ├── 00_process-architecture.md
│   ├── 01_inquiry-budget.md
│   ├── 02_post-award-preparation.md
│   ├── 03_sap-purchase-order.md
│   ├── 04_approval-order-release.md
│   ├── 05_order-confirmation.md
│   ├── 06_delivery-change-control.md
│   ├── 07_receipt-quality.md
│   ├── 08_registration-archiving.md
│   ├── 09_periodic-management.md
│   ├── 10_quality-gates-closing.md
│   └── 11_governance-raci-kpi.md
```

---

<a id="deutsch"></a>

## Deutsch

Dieses Repository ist der Prozesseinstieg für den gesamten Beschaffungszyklus von Fahrgestellen. Es umfasst den Projektbedarf, die Anfrage und Budgetierung, die SAP-Bestellung, die Terminsteuerung, den Wareneingang und die Qualitätsfreigabe sowie Zulassungsunterlagen, Archivierung und Projektabschluss. Die Prozesse sind in Module gegliedert, damit sie gezielt nachgeschlagen, abgestimmt und versioniert gepflegt werden können.

Jedes Prozessmodul ist vollständig zuerst auf Chinesisch und danach auf Deutsch aufgebaut. Prozessdiagramme, Governance-Tabellen und Checklisten sind ebenfalls zweisprachig verfügbar.

### Prozessübersicht

```mermaid
graph LR
    A["Bedarf und Anfrage"] --> B["Vorbereitung nach Zuschlag"] --> C["SAP-Bestellung"] --> D["Freigabe und formelle Bestellung"] --> E["Auftragsbestätigung"] --> F["Termin- und Änderungssteuerung"] --> G["Wareneingang und Qualität"] --> H["Zulassung und Archivierung"] --> I["Abschluss und kontinuierliche Verbesserung"]
```

### Prozessverzeichnis

| Phase | Modul | Prozessumfang | Dokument |
|---|---|---|---|
| Architektur | Prozessarchitektur | Lebenszyklus, Prozessgrenzen und Zusammenarbeit der Rollen | [Öffnen](docs/00_process-architecture.md) |
| 01 | Anfrage und Budget | Bedarf prüfen, Lieferanten anfragen, Angebote bewerten und Budget erstellen | [Öffnen](docs/01_inquiry-budget.md) |
| 02 | Beschaffungsvorbereitung nach Zuschlag | Technische Grundlage bestätigen sowie Bestellunterlagen anfordern und prüfen | [Öffnen](docs/02_post-award-preparation.md) |
| 03 | SAP-Bestellung | BANF, ME21N, Preis, Termin, Texte und Anhänge | [Öffnen](docs/03_sap-purchase-order.md) |
| 04 | Freigabe und formelle Bestellung | Bestellung prüfen, freigeben, unterzeichnen und versenden | [Öffnen](docs/04_approval-order-release.md) |
| 05 | Auftragsbestätigung AB | Bestätigung nachverfolgen, Bedingungen prüfen und Abweichungen schließen | [Öffnen](docs/05_order-confirmation.md) |
| 06 | Termin- und Änderungssteuerung | SOP, Lieferrisiken, Konfigurationsänderungen und Eskalationen | [Öffnen](docs/06_delivery-change-control.md) |
| 07 | Wareneingang und Qualität | Lieferung identifizieren, im System erfassen, prüfen und freigeben | [Öffnen](docs/07_receipt-quality.md) |
| 08 | Zulassungsunterlagen und Archivierung | Zulassungsdokumente, Versionen, Ablage und Projektabschluss | [Öffnen](docs/08_registration-archiving.md) |
| 09 | Regelmäßige Steuerung | Tägliche Nachverfolgung, wöchentliche Steuerung und monatliche Auswertung | [Öffnen](docs/09_periodic-management.md) |
| 10 | Qualitätstore und Abschluss | Sieben Qualitätstore, Prüfungen an Meilensteinen und Abschluss | [Öffnen](docs/10_quality-gates-closing.md) |
| Governance | RACI und KPI | Verantwortungsmatrix, Kennzahlen und Eskalationen bei Ausnahmen | [Öffnen](docs/11_governance-raci-kpi.md) |

### Nutzung und Pflege

1. Wählen Sie im Prozessverzeichnis die aktuelle Beschaffungsphase und beachten Sie Voraussetzungen, Rollen und Kontrollpunkte des jeweiligen Moduls.
2. Bei Abweichungen folgen Sie dem Eskalationsweg im Modul und dokumentieren Sie Prüfung und Abschluss.
3. Änderungen werden im zuständigen Modul gepflegt. Die Beitragsregeln stehen in [`CONTRIBUTING.md`](CONTRIBUTING.md); Änderungseinträge finden Sie in [`CHANGELOG.md`](CHANGELOG.md).
4. Prüfen Sie nach Änderungen an Mermaid-Diagrammen die Darstellung und fachliche Richtigkeit in der GitHub-Vorschau.

### Verzeichnisstruktur

Die zweisprachige Navigation führt zu den modularen Prozessdokumenten im Ordner `docs/`. Die Governance-Regeln und die Änderungshistorie gelten für das gesamte Repository.

<p align="center">
  <sub>Prozessstandard für die Fahrgestellbeschaffung · Chinese / Deutsch · Version V10.2</sub>
</p>
