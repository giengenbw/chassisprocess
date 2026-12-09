<p align="center">
  <img src="assets/logo.png" alt="Chassis Procurement Process" width="128" />
</p>

<h1 align="center">Chassis Procurement Process</h1>

<p align="center">Process standard for chassis procurement, from project demand through order release, delivery control, receipt, and closing.</p>

<p align="center">
  <a href="#readme-en"><img alt="English" src="https://img.shields.io/badge/English-EN-0F766E?style=for-the-badge" /></a>
  <a href="#readme-de"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-0F766E?style=for-the-badge" /></a>
  <a href="#readme-zh"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-0F766E?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="Docs" src="https://img.shields.io/badge/Docs-Markdown-083FA1?style=flat-square" />
  <img alt="version" src="https://img.shields.io/badge/version-V10.2-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-standard-334155?style=flat-square" />
</p>

<a id="readme-en"></a>

## English

### Overview

This repository is the entry point for an internal chassis-procurement process. It is documentation only. There is no application, script, or SAP connection. `CHANGELOG.md` records the current document set as V10.2: twelve modules, each written in full in Chinese and then in full in German. Diagrams, governance tables, and checklists follow the same order. There is no `LICENSE` file.

The process uses SAP transactions that appear in the modules: `CJ20N` to find a BANF, `ME21N` to create the purchase order, `ME23N` to review it, and `ME57` in the daily BANF check. Order confirmation is referred to as AB (Auftragsbestätigung). These codes are instructions for buyers working in SAP. They are not automated by this repository.

### What it does

The modules describe responsibilities, prerequisites, controls, and escalation. They do not calculate quantities or generate orders.

| Document | Scope |
|---|---|
| `docs/00_process-architecture.md` | Lifecycle and role hand-offs |
| `docs/01_inquiry-budget.md` | Demand check, supplier inquiry, quotation review, chassis budget |
| `docs/02_post-award-preparation.md` | Technical baseline and ordering documents after award |
| `docs/03_sap-purchase-order.md` | BANF, `CJ20N`, `ME21N`, price, tax code, delivery date, texts, attachments |
| `docs/04_approval-order-release.md` | Internal review, approval, and formal sending |
| `docs/05_order-confirmation.md` | AB collection, condition check, and difference closure |
| `docs/06_delivery-change-control.md` | SOP, delivery risk, configuration change, escalation |
| `docs/07_receipt-quality.md` | Arrival identification, system posting, inspection, release |
| `docs/08_registration-archiving.md` | Registration files, versions, archive, project close |
| `docs/09_periodic-management.md` | Daily, weekly, and monthly routine, including `ME57` |
| `docs/10_quality-gates-closing.md` | Seven quality gates and milestone checks |
| `docs/11_governance-raci-kpi.md` | RACI, KPIs, and exception escalation |

`docs/assets/chassis-process-house.svg` is the mark used by the previous entry page.

### Repository layout

```text
README.md
CHANGELOG.md
CONTRIBUTING.md
docs/00_process-architecture.md
docs/01_inquiry-budget.md
docs/02_post-award-preparation.md
docs/03_sap-purchase-order.md
docs/04_approval-order-release.md
docs/05_order-confirmation.md
docs/06_delivery-change-control.md
docs/07_receipt-quality.md
docs/08_registration-archiving.md
docs/09_periodic-management.md
docs/10_quality-gates-closing.md
docs/11_governance-raci-kpi.md
docs/assets/chassis-process-house.svg
```

### Requirements

A Markdown reader that can render Mermaid `graph LR` diagrams. GitHub preview is the check named in `CONTRIBUTING.md`. No runtime, package, or SAP logon is required to read the standard.

### Quick start

1. Open the module for the current stage from the table above.
2. Follow the preconditions, role, and control points in that module. Chinese text comes first; the German text of the same module follows.
3. On a deviation, use the escalation path in the module and keep the review and closure evidence.
4. Change only the module affected by a business change. Rules are in `CONTRIBUTING.md`: do not remove a historical control without process-owner approval; use `graph LR`; put node text in double quotes; do not use `%%{init}%%`, `classDef`, `style`, or `linkStyle`. Record version, date, change, and approval in `CHANGELOG.md`.

### Notes

- The standard describes how people work in SAP. It does not post a BANF, purchase order, goods receipt, or invoice.
- Module documents stay Chinese-then-German. This README is English, then German, then Chinese, and does not replace the module text.
- V10.2 in `CHANGELOG.md` is a document version, not a software release.
- Do not add customer, supplier, employee, or price data to the process files.

<a id="readme-de"></a>

## Deutsch

### Überblick

Dieses Repository ist der Einstieg in den internen Prozess der Fahrgestellbeschaffung. Es enthält nur Dokumentation. Es gibt keine Anwendung, kein Skript und keine SAP-Verbindung. `CHANGELOG.md` führt den aktuellen Dokumentenstand als V10.2: zwölf Module, jeweils vollständig zuerst auf Chinesisch und danach vollständig auf Deutsch. Diagramme, Governance-Tabellen und Checklisten folgen derselben Reihenfolge. Eine `LICENSE`-Datei ist nicht vorhanden.

In den Modulen genannte SAP-Transaktionen: `CJ20N` zum Auffinden einer BANF, `ME21N` zum Anlegen der Bestellung, `ME23N` zur Prüfung und `ME57` in der täglichen BANF-Prüfung. Die Auftragsbestätigung wird als AB bezeichnet. Diese Codes sind Arbeitsanweisungen für Personen in SAP. Dieses Repository führt sie nicht aus.

### Funktion

Die Module beschreiben Verantwortlichkeiten, Voraussetzungen, Kontrollen und Eskalation. Sie rechnen keine Mengen und erzeugen keine Belege.

| Dokument | Umfang |
|---|---|
| `docs/00_process-architecture.md` | Lebenszyklus und Übergaben zwischen Rollen |
| `docs/01_inquiry-budget.md` | Bedarfsprüfung, Lieferantenanfrage, Angebotsprüfung, Fahrgestellbudget |
| `docs/02_post-award-preparation.md` | Technische Grundlage und Bestellunterlagen nach Zuschlag |
| `docs/03_sap-purchase-order.md` | BANF, `CJ20N`, `ME21N`, Preis, Steuerkennzeichen, Liefertermin, Texte, Anhänge |
| `docs/04_approval-order-release.md` | Interne Prüfung, Freigabe und formeller Versand |
| `docs/05_order-confirmation.md` | AB einholen, Bedingungen prüfen, Abweichungen schließen |
| `docs/06_delivery-change-control.md` | SOP, Lieferrisiko, Konfigurationsänderung, Eskalation |
| `docs/07_receipt-quality.md` | Anlieferung erkennen, im System erfassen, prüfen, freigeben |
| `docs/08_registration-archiving.md` | Zulassungsunterlagen, Versionen, Ablage, Projektabschluss |
| `docs/09_periodic-management.md` | Täglicher, wöchentlicher und monatlicher Rhythmus, einschließlich `ME57` |
| `docs/10_quality-gates-closing.md` | Sieben Qualitätstore und Prüfungen an Meilensteinen |
| `docs/11_governance-raci-kpi.md` | RACI, KPI und Eskalation bei Ausnahmen |

`docs/assets/chassis-process-house.svg` ist das Zeichen der bisherigen Einstiegsseite.

### Verzeichnisstruktur

```text
README.md
CHANGELOG.md
CONTRIBUTING.md
docs/00_process-architecture.md
docs/01_inquiry-budget.md
docs/02_post-award-preparation.md
docs/03_sap-purchase-order.md
docs/04_approval-order-release.md
docs/05_order-confirmation.md
docs/06_delivery-change-control.md
docs/07_receipt-quality.md
docs/08_registration-archiving.md
docs/09_periodic-management.md
docs/10_quality-gates-closing.md
docs/11_governance-raci-kpi.md
docs/assets/chassis-process-house.svg
```

### Voraussetzungen

Ein Markdown-Leser, der Mermaid-Diagramme mit `graph LR` darstellt. Die in `CONTRIBUTING.md` genannte Prüfung ist die GitHub-Vorschau. Zum Lesen des Standards sind keine Laufzeit, kein Paket und keine SAP-Anmeldung erforderlich.

### Schnellstart

1. Das Modul der aktuellen Phase aus der Tabelle öffnen.
2. Voraussetzungen, Rolle und Kontrollpunkte dieses Moduls beachten. Der chinesische Text steht vorn; der deutsche Text desselben Moduls folgt danach.
3. Bei einer Abweichung den Eskalationsweg im Modul nutzen und Prüfung sowie Abschluss belegen.
4. Nur das von der fachlichen Änderung betroffene Modul ändern. Regeln in `CONTRIBUTING.md`: historische Kontrollpunkte nur mit Freigabe der Prozessverantwortlichen entfernen; `graph LR` verwenden; Knotentext in doppelte Anführungszeichen setzen; `%%{init}%%`, `classDef`, `style` und `linkStyle` nicht verwenden. Version, Datum, Änderung und Freigabe in `CHANGELOG.md` festhalten.

### Hinweise

- Der Standard beschreibt die Arbeit von Personen in SAP. Er bucht keine BANF, Bestellung, keinen Wareneingang und keine Rechnung.
- Die Moduldateien bleiben Chinesisch-dann-Deutsch. Diese README ist Englisch, dann Deutsch, dann Chinesisch und ersetzt den Modultext nicht.
- V10.2 in `CHANGELOG.md` ist eine Dokumentversion, keine Softwareversion.
- Keine Kunden-, Lieferanten-, Mitarbeiter- oder Preisdaten in die Prozessdateien schreiben.

<a id="readme-zh"></a>

## 中文

### 概述

本仓库是内部底盘采购流程的入口，只有文档，没有应用程序、脚本或 SAP 连接。`CHANGELOG.md` 将当前文档集记为 V10.2：十二个模块，每份先写完整中文，再写完整德文。流程图、治理表和检查清单采用同一顺序。仓库中没有 `LICENSE` 文件。

模块中出现的 SAP 事务码包括：用 `CJ20N` 查找 BANF，用 `ME21N` 创建采购订单，用 `ME23N` 复核，日常 BANF 检查使用 `ME57`。订单确认称为 AB（Auftragsbestätigung）。这些代码是采购人员在 SAP 中的操作说明，本仓库不会自动执行。

### 功能

各模块说明职责、前置条件、控制点和升级路径。它们不计算数量，也不生成凭证。

| 文档 | 范围 |
|---|---|
| `docs/00_process-architecture.md` | 生命周期与角色交接 |
| `docs/01_inquiry-budget.md` | 需求核对、供应商询价、报价评审、底盘预算 |
| `docs/02_post-award-preparation.md` | 中标后的技术基准和订购资料 |
| `docs/03_sap-purchase-order.md` | BANF、`CJ20N`、`ME21N`、价格、税码、交期、文本和附件 |
| `docs/04_approval-order-release.md` | 内部复核、审批和正式发送 |
| `docs/05_order-confirmation.md` | 催收 AB、审核条件并关闭差异 |
| `docs/06_delivery-change-control.md` | SOP、交付风险、配置变更和升级 |
| `docs/07_receipt-quality.md` | 到货识别、系统登记、检验和放行 |
| `docs/08_registration-archiving.md` | 注册文件、版本、归档和项目结案 |
| `docs/09_periodic-management.md` | 日、周、月例行工作，包括 `ME57` |
| `docs/10_quality-gates-closing.md` | 七个质量门和里程碑检查 |
| `docs/11_governance-raci-kpi.md` | RACI、KPI 和例外升级 |

`docs/assets/chassis-process-house.svg` 是原先入口页使用的标识。

### 仓库结构

```text
README.md
CHANGELOG.md
CONTRIBUTING.md
docs/00_process-architecture.md
docs/01_inquiry-budget.md
docs/02_post-award-preparation.md
docs/03_sap-purchase-order.md
docs/04_approval-order-release.md
docs/05_order-confirmation.md
docs/06_delivery-change-control.md
docs/07_receipt-quality.md
docs/08_registration-archiving.md
docs/09_periodic-management.md
docs/10_quality-gates-closing.md
docs/11_governance-raci-kpi.md
docs/assets/chassis-process-house.svg
```

### 环境要求

需要能渲染 Mermaid `graph LR` 图的 Markdown 阅读器。`CONTRIBUTING.md` 指定用 GitHub 预览做检查。阅读本标准不需要运行时、软件包或 SAP 登录。

### 快速开始

1. 从上表打开当前阶段对应的模块。
2. 按该模块中的前置条件、角色和控制点执行。中文在前，同一模块的德文在后。
3. 出现偏差时，按模块中的升级路径处理，并保留审核和关闭证据。
4. 只修改业务变化所对应的模块。`CONTRIBUTING.md` 的规则：未经流程负责人批准，不得删除历史控制点；Mermaid 使用 `graph LR`；节点文字使用双引号；不要使用 `%%{init}%%`、`classDef`、`style` 或 `linkStyle`。在 `CHANGELOG.md` 记录版本、日期、变更和批准信息。

### 说明

- 本标准描述人员如何在 SAP 中工作。它不会过账 BANF、采购订单、收货或发票。
- 模块文档保持中文在前、德文在后。本 README 的顺序是英文、德文、中文，不能代替模块正文。
- `CHANGELOG.md` 中的 V10.2 是文档版本，不是软件版本。
- 不要把客户、供应商、员工或价格数据写入流程文件。
