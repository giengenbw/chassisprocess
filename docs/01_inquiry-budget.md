# 第一部分：询价与预算

> **流程目标**：形成技术完整、商务可比且可追溯的采购基准。  
> **主要责任角色**：底盘采购；协同角色：项目、技术、投标。  
> **关键控制**：资料完整性、配置一致性、报价有效期与风险假设。

<a id="p03"></a>

## 3. 询价输入资料完整性检查

```mermaid
graph LR
    A["收到询价任务"] --> B{"是否有项目名称和项目号"}
    B -- 否 --> B1["向需求方补充项目资料"]
    B1 --> B
    B -- 是 --> C{"是否有底盘技术规格书"}
    C -- 否 --> C1["向技术岗位索取规格书"]
    C1 --> C
    C -- 是 --> D{"是否有必选代码"}
    D -- 否 --> D1["确认所有必须配置"]
    D1 --> D
    D -- 是 --> E{"是否有禁用代码"}
    E -- 否 --> E1["确认不得提供的配置"]
    E1 --> E
    E -- 是 --> F{"是否有报价截止日期"}
    F -- 否 --> F1["向需求方确认截止时间"]
    F1 --> F
    F -- 是 --> G{"是否有目标交期或SOP"}
    G -- 否 --> G1["向项目或计划岗位确认"]
    G1 --> G
    G -- 是 --> H{"是否明确GSR和注册要求"}
    H -- 否 --> H1["向技术岗位确认法规要求"]
    H1 --> H
    H -- 是 --> I["资料完整，可以询价"]
```

<a id="p04"></a>

## 4. 询价文件夹建立与命名

```mermaid
graph LR
    A["取得车辆类型"] --> B["取得项目地点或客户简称"]
    B --> C["取得项目号"]
    C --> D["取得PSP主编号"]
    D --> E["取得供应商简称"]
    E --> F["组合文件夹名称"]
    F --> G["车辆类型 + 地点 + A项目号 + P主编号 + 供应商简称"]
    G --> H["建立询价文件夹"]
    H --> I["保存内部需求邮件"]
    I --> J["保存技术规格书"]
    J --> K["保存招标或需求清单"]
    K --> L["保存所有外发和回复邮件"]
```

<a id="p05"></a>

## 5. 供应商询价发送流程

```mermaid
graph LR
    A["选择供应商联系人"] --> B["核对供应商主体和地区"]
    B --> C["新建询价邮件"]
    C --> D["附加技术规格书"]
    D --> E["附加需求清单或招标文件"]
    E --> F["写明必选代码必须包含"]
    F --> G["写明禁用代码不得包含"]
    G --> H["写明必须满足GSR要求"]
    H --> I["写明报价截止日期"]
    I --> J["写明目标交期和交付地点"]
    J --> K["要求单列首次参数化或一次性费用"]
    K --> L["抄送内部需求方"]
    L --> M["发送邮件"]
    M --> N["将邮件保存至询价文件夹"]
```

<a id="p06"></a>

## 6. 报价催收流程

```mermaid
graph LR
    A["登记询价发送日期"] --> B["登记报价截止日期"]
    B --> C{"截止日前是否收到报价"}
    C -- 是 --> D["登记报价收到日期"]
    D --> E["进入报价审核"]
    C -- 否 --> F["发送第一次催办"]
    F --> G["记录催办日期和供应商答复"]
    G --> H{"供应商是否承诺提交日期"}
    H -- 是 --> I["登记承诺日期"]
    I --> J{"承诺日期是否收到"}
    J -- 是 --> D
    J -- 否 --> K["第二次催办并升级"]
    H -- 否 --> K
    K --> L["通知项目或投标负责人风险"]
    L --> C
```

<a id="p07"></a>

## 7. 报价技术审核流程

```mermaid
graph LR
    A["收到供应商报价"] --> B["核对车辆型号"]
    B --> C["核对驱动形式和轴型"]
    C --> D["核对轴距和总质量"]
    D --> E["核对发动机和排放配置"]
    E --> F["逐项核对必选代码"]
    F --> G{"必选代码是否全部包含"}
    G -- 否 --> G1["列入新增清单"]
    G -- 是 --> H["逐项核对禁用代码"]
    G1 --> H
    H --> I{"是否包含禁用代码"}
    I -- 是 --> I1["列入删除清单"]
    I -- 否 --> J["核对技术规格每一条要求"]
    I1 --> J
    J --> K{"描述或代码是否有冲突"}
    K -- 是 --> K1["列入修改或待确认清单"]
    K -- 否 --> L["技术审核完成"]
    K1 --> L
```

<a id="p08"></a>

## 8. 报价商务审核流程

```mermaid
graph LR
    A["技术审核完成"] --> B["核对报价数量"]
    B --> C["核对单台净价"]
    C --> D["核对折扣和附加费"]
    D --> E["核对首次参数化费用"]
    E --> F["核对运输费用"]
    F --> G["核对币种和税务口径"]
    G --> H["核对付款条件"]
    H --> I["核对报价有效期"]
    I --> J["核对交期及起算点"]
    J --> K["核对交付地点"]
    K --> L{"是否有价格调整或保留条款"}
    L -- 是 --> M["记录商务风险"]
    L -- 否 --> N["商务审核完成"]
    M --> N
```

<a id="p09"></a>

## 9. 报价偏差处理流程

```mermaid
graph LR
    A["汇总技术和商务差异"] --> B["分类为新增"]
    A --> C["分类为删除"]
    A --> D["分类为修改"]
    A --> E["分类为待内部确认"]
    E --> F["提交技术或项目负责人判断"]
    F --> G["取得书面决定"]
    B --> H["形成供应商差异清单"]
    C --> H
    D --> H
    G --> H
    H --> I["发送供应商修订要求"]
    I --> J["收到修订报价"]
    J --> K["重新进行完整技术审核"]
    K --> L["重新进行完整商务审核"]
    L --> M{"是否仍有偏差"}
    M -- 是 --> A
    M -- 否 --> N["确定最终有效报价"]
```

<a id="p10"></a>

## 10. 预算与预核算流程

```mermaid
graph LR
    A["最终报价审核通过"] --> B["打开底盘预算模板"]
    B --> C["录入供应商和车型"]
    C --> D["录入数量和单台净价"]
    D --> E["录入附加费和一次性费用"]
    E --> F["录入交期和报价有效期"]
    F --> G["录入供应商额外选项"]
    G --> H["写明价格口径和假设"]
    H --> I["附加最终报价"]
    I --> J["附加完成的需求清单"]
    J --> K["附加技术规格书"]
    K --> L["附加关键澄清记录"]
    L --> M["提交投标或项目负责人"]
    M --> N["保存预核算和发送邮件"]
    N --> O{"项目是否继续"}
    O -- 否 --> P["移入已关闭目录"]
    O -- 是 --> Q["等待中标后的采购输入"]
```

---

<a id="c2"></a>

[← 返回总目录](../README.md)

---

## Deutsch · Teil 1: Anfrage und Budget

> **Prozessziel:** Eine technisch vollständige, kaufmännisch vergleichbare und nachvollziehbare Beschaffungsgrundlage erstellen.<br>
> **Hauptverantwortlich:** Fahrgestellbeschaffung; beteiligt: Projekt, Technik und Ausschreibung.<br>
> **Wichtige Kontrollen:** Vollständigkeit der Unterlagen, konsistente Konfiguration, Angebotsgültigkeit und dokumentierte Risikoannahmen.

### 3. Vollständigkeit der Anfrageunterlagen prüfen

```mermaid
graph LR
    A["Anfrage erhalten"] --> B{"Projektname und Projekt-ID vorhanden"}
    B -- Nein --> B1["Fehlende Projektdaten beim Anforderer anfordern"]
    B1 --> B
    B -- Ja --> C{"Technische Fahrgestellspezifikation vorhanden"}
    C -- Nein --> C1["Spezifikation bei der Technik anfordern"]
    C1 --> C
    C -- Ja --> D{"Pflichtcodes vorhanden"}
    D -- Nein --> D1["Alle erforderlichen Konfigurationen bestätigen"]
    D1 --> D
    D -- Ja --> E{"Ausschlusscodes vorhanden"}
    E -- Nein --> E1["Nicht zulässige Konfigurationen bestätigen"]
    E1 --> E
    E -- Ja --> F{"Angebotsfrist vorhanden"}
    F -- Nein --> F1["Frist beim Anforderer bestätigen"]
    F1 --> F
    F -- Ja --> G{"Gewünschter Liefertermin oder SOP vorhanden"}
    G -- Nein --> G1["Mit Projekt oder Planung abstimmen"]
    G1 --> G
    G -- Ja --> H{"GSR- und Zulassungsanforderungen geklärt"}
    H -- Nein --> H1["Gesetzliche Anforderungen mit Technik klären"]
    H1 --> H
    H -- Ja --> I["Unterlagen vollständig; Anfrage kann versendet werden"]
```

### 4. Anfrageordner anlegen und benennen

```mermaid
graph LR
    A["Fahrzeugtyp ermitteln"] --> B["Projektstandort oder Kundenkürzel ermitteln"]
    B --> C["Projekt-ID ermitteln"]
    C --> D["PSP-Hauptnummer ermitteln"]
    D --> E["Lieferantenkürzel ermitteln"]
    E --> F["Ordnernamen zusammensetzen"]
    F --> G["Fahrzeugtyp + Standort + A-Projekt-ID + P-PSP-Nummer + Lieferantenkürzel"]
    G --> H["Anfrageordner anlegen"]
    H --> I["Interne Bedarfs-E-Mail speichern"]
    I --> J["Technische Spezifikation speichern"]
    J --> K["Ausschreibungs- oder Bedarfsunterlagen speichern"]
    K --> L["Gesamte externe Korrespondenz speichern"]
```

### 5. Anfrage an Lieferanten versenden

```mermaid
graph LR
    A["Lieferantenkontakt auswählen"] --> B["Lieferantenunternehmen und Region prüfen"]
    B --> C["Anfrage-E-Mail erstellen"]
    C --> D["Technische Spezifikation anhängen"]
    D --> E["Bedarfsliste oder Ausschreibungsunterlagen anhängen"]
    E --> F["Auf erforderliche Pflichtcodes hinweisen"]
    F --> G["Auf ausgeschlossene Codes hinweisen"]
    G --> H["GSR-Anforderungen verbindlich angeben"]
    H --> I["Angebotsfrist angeben"]
    I --> J["Gewünschten Liefertermin und Lieferort angeben"]
    J --> K["Erstparametrierungs- und Einmalkosten separat ausweisen lassen"]
    K --> L["Interne Anforderer in Kopie setzen"]
    L --> M["E-Mail senden"]
    M --> N["E-Mail im Anfrageordner speichern"]
```

### 6. Angebote nachverfolgen

```mermaid
graph LR
    A["Versanddatum der Anfrage erfassen"] --> B["Angebotsfrist erfassen"]
    B --> C{"Angebot vor Frist erhalten"}
    C -- Ja --> D["Eingangsdatum des Angebots erfassen"]
    D --> E["Angebotsprüfung starten"]
    C -- Nein --> F["Erste Erinnerung senden"]
    F --> G["Erinnerungsdatum und Lieferantenantwort dokumentieren"]
    G --> H{"Lieferant nennt verbindlichen Abgabetermin"}
    H -- Ja --> I["Zugesagten Termin erfassen"]
    I --> J{"Angebot bis zum zugesagten Termin erhalten"}
    J -- Ja --> D
    J -- Nein --> K["Zweite Erinnerung senden und eskalieren"]
    H -- Nein --> K
    K --> L["Projekt- oder Ausschreibungsverantwortliche über Risiko informieren"]
    L --> C
```

### 7. Technische Angebotsprüfung

```mermaid
graph LR
    A["Lieferantenangebot erhalten"] --> B["Fahrzeugmodell prüfen"]
    B --> C["Antriebsart und Achskonfiguration prüfen"]
    C --> D["Radstand und Gesamtgewicht prüfen"]
    D --> E["Motor- und Abgaskonfiguration prüfen"]
    E --> F["Pflichtcodes einzeln abgleichen"]
    F --> G{"Alle Pflichtcodes enthalten"}
    G -- Nein --> G1["In Ergänzungsliste aufnehmen"]
    G -- Ja --> H["Ausschlusscodes einzeln abgleichen"]
    G1 --> H
    H --> I{"Ausschlusscode enthalten"}
    I -- Ja --> I1["In Streichliste aufnehmen"]
    I -- Nein --> J["Alle Anforderungen der technischen Spezifikation prüfen"]
    I1 --> J
    J --> K{"Widerspruch in Beschreibung oder Code"}
    K -- Ja --> K1["In Änderungs- oder Klärungsliste aufnehmen"]
    K -- Nein --> L["Technische Prüfung abgeschlossen"]
    K1 --> L
```

### 8. Kaufmännische Angebotsprüfung

```mermaid
graph LR
    A["Technische Prüfung abgeschlossen"] --> B["Angebotsmenge prüfen"]
    B --> C["Netto-Einzelpreis prüfen"]
    C --> D["Rabatte und Zuschläge prüfen"]
    D --> E["Erstparametrierungskosten prüfen"]
    E --> F["Transportkosten prüfen"]
    F --> G["Währung und Steuerbasis prüfen"]
    G --> H["Zahlungsbedingungen prüfen"]
    H --> I["Angebotsgültigkeit prüfen"]
    I --> J["Lieferzeit und deren Berechnungsbeginn prüfen"]
    J --> K["Lieferort prüfen"]
    K --> L{"Preisanpassungsklausel oder Vorbehalt vorhanden"}
    L -- Ja --> M["Kaufmännisches Risiko dokumentieren"]
    L -- Nein --> N["Kaufmännische Prüfung abgeschlossen"]
    M --> N
```

### 9. Angebotsabweichungen behandeln

```mermaid
graph LR
    A["Technische und kaufmännische Abweichungen zusammenfassen"] --> B["Als Ergänzung klassifizieren"]
    A --> C["Als Streichung klassifizieren"]
    A --> D["Als Änderung klassifizieren"]
    A --> E["Als intern zu klären klassifizieren"]
    E --> F["Entscheidung von Technik oder Projektleitung einholen"]
    F --> G["Schriftliche Entscheidung erhalten"]
    B --> H["Abweichungsliste für Lieferanten erstellen"]
    C --> H
    D --> H
    G --> H
    H --> I["Überarbeitung beim Lieferanten anfordern"]
    I --> J["Überarbeitetes Angebot erhalten"]
    J --> K["Vollständige technische Prüfung wiederholen"]
    K --> L["Vollständige kaufmännische Prüfung wiederholen"]
    L --> M{"Weitere Abweichungen vorhanden"}
    M -- Ja --> A
    M -- Nein --> N["Finales gültiges Angebot festlegen"]
```

### 10. Budget und Vorkalkulation erstellen

```mermaid
graph LR
    A["Finales Angebot freigegeben"] --> B["Budgetvorlage für Fahrgestelle öffnen"]
    B --> C["Lieferant und Fahrzeugmodell eintragen"]
    C --> D["Menge und Netto-Einzelpreis eintragen"]
    D --> E["Zuschläge und Einmalkosten eintragen"]
    E --> F["Lieferzeit und Angebotsgültigkeit eintragen"]
    F --> G["Zusätzliche Lieferantenoptionen eintragen"]
    G --> H["Preisgrundlage und Annahmen dokumentieren"]
    H --> I["Finales Angebot beifügen"]
    I --> J["Vollständige Bedarfsliste beifügen"]
    J --> K["Technische Spezifikation beifügen"]
    K --> L["Wichtige Klärungen beifügen"]
    L --> M["An Ausschreibungs- oder Projektleitung senden"]
    M --> N["Vorkalkulation und E-Mail speichern"]
    N --> O{"Projekt wird fortgeführt"}
    O -- Nein --> P["In den Ordner für geschlossene Projekte verschieben"]
    O -- Ja --> Q["Beschaffungsstart nach Zuschlag abwarten"]
```

[← Zurück zum Verzeichnis](../README.md)
