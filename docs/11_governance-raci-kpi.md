# 附录：流程治理标准

## RACI 职责矩阵

> R = 执行负责；A = 最终负责；C = 协商参与；I = 知会。

| 核心流程 | 采购 | 项目 | 技术 | 计划 | 审批人 | 物流 | 质量 | 供应商 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 需求完整性确认 | R | A | C | C | I | I | I | I |
| 询价与报价审核 | A/R | C | C | I | I | I | I | R |
| 最终订购资料确认 | R | A | C | C | I | I | I | R |
| SAP订单创建 | R | C | I | C | A | I | I | I |
| 正式订单发送 | R | I | I | I | A | I | I | I |
| AB审核 | A/R | C | C | C | I | I | I | R |
| 交期与变更管理 | R | A | C | C | I | I | I | R |
| 到货与系统登记 | C | I | I | I | I | A/R | C | I |
| 质量放行 | C | I | C | I | I | C | A/R | I |
| 供应商异常关闭 | A/R | C | C | I | I | C | R | R |
| 资料归档与结案 | A/R | I | I | I | I | C | C | I |

## KPI 与控制指标

| 指标 | 定义 | 建议目标 | 预警阈值 | 管理频率 |
|---|---|---:|---:|---|
| 报价按期回复率 | 按期收到报价数 / 到期询价数 | ≥95% | <90% | 月度 |
| 报价一次通过率 | 无需修订的报价数 / 已审核报价数 | ≥90% | <80% | 月度 |
| AB按期返回率 | 期限内收到AB的订单数 / 已发订单数 | ≥95% | <90% | 周度/月度 |
| AB无偏差率 | 无偏差AB数 / 已审核AB数 | ≥95% | <90% | 月度 |
| 准时交付率 | 按确认日期到货数 / 到货总数 | ≥95% | <90% | 月度 |
| 到货一次放行率 | 首检放行数 / 已检底盘数 | ≥98% | <95% | 月度 |
| 关键附件完整率 | 附件完整订单数 / 抽查订单数 | 100% | <98% | 月度 |
| 红色风险按期关闭率 | 按期关闭红色风险数 / 红色风险总数 | 100% | <95% | 周度 |

## 例外与升级机制

```mermaid
graph LR
    A["识别偏差或例外"] --> B["评估技术、成本、交期和合规影响"] --> C{"能否在标准流程内解决"}
    C -- 是 --> D["责任人制定纠正措施"] --> E["在规定期限内关闭"] --> F["保存证据并更新流程记录"]
    C -- 否 --> G["提交流程负责人和授权审批人"] --> H["记录例外范围、期限和补救措施"] --> I["批准或拒绝"]
    I -- 批准 --> E
    I -- 拒绝 --> J["停止业务并恢复标准流程"]
```

## 变更记录模板

| 版本 | 日期 | 变更类型 | 变更内容 | 影响流程 | 发起人 | 审核人 | 批准人 |
|---|---|---|---|---|---|---|---|
| V9.0 | YYYY-MM-DD | 兼容性修复 | 移除GitHub不稳定的Mermaid初始化和自定义样式，统一采用原生语法 | 全流程 |  |  |  |

## 发布前检查

- [ ] 所有 Mermaid 图已使用GitHub原生语法并在README中正常渲染
- [ ] 所有目录链接能够跳转到对应流程
- [ ] 流程负责人、执行人和审批人已确认
- [ ] SAP事务、字段、邮箱和文件路径仍然有效
- [ ] 所有质量门均有明确输入、判断条件和输出
- [ ] 所有例外均有书面审批与关闭证据
- [ ] 旧版本已标记为失效或归档
- [ ] 主分支中的 README 为唯一受控发布版本

[← 返回总目录](../README.md)

---

## Deutsch · Anhang: Prozessgovernance

## RACI-Verantwortungsmatrix

> R = Durchführungsverantwortung; A = Gesamtverantwortung; C = konsultiert; I = informiert.

| Kernprozess | Beschaffung | Projekt | Technik | Planung | Freigabe | Logistik | Qualität | Lieferant |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Vollständigkeit des Bedarfs bestätigen | R | A | C | C | I | I | I | I |
| Anfrage und Angebotsprüfung | A/R | C | C | I | I | I | I | R |
| Finale Bestellunterlagen bestätigen | R | A | C | C | I | I | I | R |
| SAP-Bestellung anlegen | R | C | I | C | A | I | I | I |
| Formelle Bestellung versenden | R | I | I | I | A | I | I | I |
| AB prüfen | A/R | C | C | C | I | I | I | R |
| Liefertermine und Änderungen steuern | R | A | C | C | I | I | I | R |
| Wareneingang und Systemerfassung | C | I | I | I | I | A/R | C | I |
| Qualitätsfreigabe | C | I | C | I | I | C | A/R | I |
| Lieferantenabweichung schließen | A/R | C | C | I | I | C | R | R |
| Unterlagen archivieren und Projekt schließen | A/R | I | I | I | I | C | C | I |

## KPI und Kontrollkennzahlen

| Kennzahl | Definition | Zielwert | Warnschwelle | Häufigkeit |
|---|---|---:|---:|---|
| Pünktliche Angebotsrücklaufquote | Fristgerecht erhaltene Angebote / fällige Anfragen | ≥95% | <90% | Monatlich |
| Erstfreigabequote der Angebote | Angebote ohne Überarbeitung / geprüfte Angebote | ≥90% | <80% | Monatlich |
| Pünktliche Rücklaufquote der AB | Fristgerecht erhaltene AB / versendete Bestellungen | ≥95% | <90% | Wöchentlich/monatlich |
| AB ohne Abweichung | AB ohne Abweichung / geprüfte AB | ≥95% | <90% | Monatlich |
| Pünktliche Lieferquote | Zum bestätigten Termin eingetroffene Lieferungen / alle Lieferungen | ≥95% | <90% | Monatlich |
| Qualitäts-Erstfreigabequote | Beim ersten Prüfschritt freigegebene Fahrgestelle / geprüfte Fahrgestelle | ≥98% | <95% | Monatlich |
| Vollständigkeit wichtiger Anhänge | Bestellungen mit vollständigen Anhängen / geprüfte Bestellungen | 100% | <98% | Monatlich |
| Fristgerechter Abschluss roter Risiken | Fristgerecht geschlossene rote Risiken / alle roten Risiken | 100% | <95% | Wöchentlich |

## Ausnahmen und Eskalationsmechanismus

```mermaid
graph LR
    A["Abweichung oder Ausnahme feststellen"] --> B["Technische, Kosten-, Termin- und Compliance-Auswirkung bewerten"] --> C{"Innerhalb des Standardprozesses lösbar"}
    C -- Ja --> D["Verantwortliche legen Korrekturmaßnahme fest"] --> E["Innerhalb der Frist abschließen"] --> F["Nachweis speichern und Prozessprotokoll aktualisieren"]
    C -- Nein --> G["An Prozessverantwortliche und autorisierte Freigabeperson eskalieren"] --> H["Umfang, Frist und Abhilfemaßnahmen dokumentieren"] --> I["Genehmigen oder ablehnen"]
    I -- Genehmigt --> E
    I -- Abgelehnt --> J["Vorgang stoppen und Standardprozess wieder aufnehmen"]
```

## Vorlage für Änderungsprotokolle

| Version | Datum | Änderungstyp | Änderung | Betroffene Prozesse | Eingebracht von | Geprüft von | Freigegeben von |
|---|---|---|---|---|---|---|---|
| V9.0 | YYYY-MM-DD | Kompatibilitätskorrektur | Instabile Mermaid-Initialisierung und benutzerdefinierte Styles entfernt; native Syntax vereinheitlicht | Alle Prozesse |  |  |  |

## Checkliste vor Veröffentlichung

- [ ] Alle Mermaid-Diagramme verwenden GitHub-kompatible Syntax und werden korrekt dargestellt.
- [ ] Alle Verzeichnislinks führen zum richtigen Prozessdokument.
- [ ] Prozessverantwortliche, Ausführende und Freigebende haben den Inhalt bestätigt.
- [ ] SAP-Transaktionen, Felder, E-Mail-Adressen und Dateipfade sind aktuell.
- [ ] Jedes Qualitätstor hat klar definierte Eingaben, Entscheidungskriterien und Ergebnisse.
- [ ] Für alle Ausnahmen liegen schriftliche Freigaben und Abschlussnachweise vor.
- [ ] Frühere Versionen sind als ungültig gekennzeichnet oder archiviert.
- [ ] Die README im Hauptbranch ist die einzige kontrollierte Veröffentlichung.

[← Zurück zum Verzeichnis](../README.md)
