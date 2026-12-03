# 第六部分：交期与变更管控

> **流程目标**：使供应商交付计划与项目SOP、配置冻结和生产需求持续一致。  
> **主要责任角色**：底盘采购；协同角色：项目、计划、技术、供应商。  
> **关键控制**：周度更新、风险分级、书面变更、升级与闭环。

<a id="p28"></a>

## 28. 每周交期管控数据更新

```mermaid
graph LR
    A["每周五上午取得最新SOP"] --> B["导入底盘总表"]
    B --> C["匹配项目号和PSP"]
    C --> D["更新每台底盘SOP"]
    D --> E["导入供应商最新交期"]
    E --> F["更新变更截止日期"]
    F --> G["更新底盘当前状态"]
    G --> H["更新责任人和下一跟进日"]
    H --> I["保存更新版本"]
    I --> J["保留上一版本用于追溯"]
```

<a id="p29"></a>

## 29. 管控对象筛选流程

```mermaid
graph LR
    A["读取底盘总表"] --> B["筛选已下单项目"]
    B --> C["排除已取消订单"]
    C --> D["排除已最终关闭项目"]
    D --> E{"状态是否已在本地仓库"}
    E -- 是 --> F["移出交期催办清单"]
    E -- 否 --> G{"状态是否已在指定第三方仓库"}
    G -- 是 --> F
    G -- 否 --> H["保留在管控清单"]
    H --> I{"SOP是否在未来一个季度"}
    I -- 是 --> J["列为重点监管"]
    I -- 否 --> K["列为常规监管"]
```

<a id="p30"></a>

## 30. 交期差异计算流程

```mermaid
graph LR
    A["取得最新SOP日期"] --> B["取得当前预计到货日期"]
    B --> C["计算差异=SOP-预计到货"]
    C --> D{"差异结果"}
    D -- 正数 --> E["底盘早于SOP到货"]
    D -- 0 --> F["底盘在SOP当天到货"]
    D -- 负数 --> G["底盘晚于SOP到货"]
    E --> H{"是否大于30天"}
    H -- 否 --> I["通常可接受并继续观察"]
    H -- 是 --> J["评估仓储和资金占用"]
    G --> K{"是否小于等于-14天"}
    K -- 否 --> L["确认生产是否可吸收"]
    K -- 是 --> M["严重晚交并升级处理"]
```

<a id="p31"></a>

## 31. 交期风险分级流程

```mermaid
graph LR
    A["完成交期差异计算"] --> B{"供应商是否确认交期"}
    B -- 否 --> C["红色风险"]
    B -- 是 --> D{"是否已影响SOP"}
    D -- 是 --> C
    D -- 否 --> E{"晚交是否超过14天"}
    E -- 是 --> F["橙色风险"]
    E -- 否 --> G{"过早是否超过30天"}
    G -- 是 --> F
    G -- 否 --> H{"是否临近变更截止日期"}
    H -- 是 --> I["黄色风险"]
    H -- 否 --> J["绿色风险"]
    C --> K["立即升级并制定替代方案"]
    F --> L["书面纠正措施和高频跟进"]
    I --> M["书面确认并设置下一跟进日"]
    J --> N["保持周度监控"]
```

<a id="p32"></a>

## 32. 供应商交期催办与调整流程

```mermaid
graph LR
    A["识别需提前或推迟的底盘"] --> B["准备项目和订单信息"]
    B --> C["说明当前SOP和现行交期"]
    C --> D["说明要求的新交期"]
    D --> E["向供应商发送书面请求"]
    E --> F{"供应商是否接受"}
    F -- 是 --> G["取得书面确认"]
    G --> H["更新总表和SAP必要字段"]
    F -- 否 --> I["要求最早可行日期及原因"]
    I --> J["评估生产影响"]
    J --> K{"项目是否接受"}
    K -- 是 --> L["记录批准后的交期"]
    K -- 否 --> M["升级管理并研究替代方案"]
    L --> H
    M --> N["持续跟进直至关闭"]
```

<a id="p33"></a>

## 33. 变更截止日期管理流程

```mermaid
graph LR
    A["读取供应商变更截止日期"] --> B["计算距离截止日天数"]
    B --> C{"是否仍有未决技术问题"}
    C -- 否 --> D["标记配置冻结"]
    C -- 是 --> E{"是否临近截止日"}
    E -- 否 --> F["设置内部决定期限"]
    F --> G["跟进项目和技术确认"]
    E -- 是 --> H["立即发送升级通知"]
    H --> I["召开快速决策或书面会签"]
    I --> J{"能否在截止日前决定"}
    J -- 是 --> K["正式向供应商提交变更"]
    J -- 否 --> L["评估错过截止日的费用和交期风险"]
    K --> M["取得修订资料和确认"]
    L --> N["管理层决定接受或取消变更"]
```

<a id="p34"></a>

## 34. 下单后配置变更流程

```mermaid
graph LR
    A["收到配置变更请求"] --> B["登记请求人/日期/原因"]
    B --> C["记录当前配置与目标配置"]
    C --> D["技术评估可行性"]
    D --> E["供应商评估可实施性"]
    E --> F["供应商报价变更费用"]
    F --> G["供应商说明交期影响"]
    G --> H["评估GSR和注册影响"]
    H --> I{"项目和技术是否批准"}
    I -- 否 --> J["书面拒绝并关闭"]
    I -- 是 --> K["取得修订订购资料"]
    K --> L["修改SAP订单"]
    L --> M["重新审批"]
    M --> N["正式向供应商确认变更"]
    N --> O["取得修订AB"]
    O --> P["更新总表和项目档案"]
```

---

<a id="c7"></a>

[← 返回总目录](../README.md)

---

## Deutsch · Teil 6: Termin- und Änderungssteuerung

> **Prozessziel:** Lieferplan des Lieferanten, Projekt-SOP, Konfigurationsfixierung und Produktionsbedarf laufend aufeinander abstimmen.<br>
> **Hauptverantwortlich:** Fahrgestellbeschaffung; beteiligt: Projekt, Planung, Technik und Lieferant.<br>
> **Wichtige Kontrollen:** Wöchentliche Aktualisierung, Risikoeinstufung, schriftliche Änderungen, Eskalation und Abschluss.

### 28. Wöchentliche Aktualisierung der Lieferterminsteuerung

```mermaid
graph LR
    A["Freitags morgens aktuelle SOP abrufen"] --> B["In die Fahrgestellübersicht übernehmen"]
    B --> C["Projekt-ID und PSP zuordnen"]
    C --> D["SOP je Fahrgestell aktualisieren"]
    D --> E["Aktuelle Liefertermine des Lieferanten eintragen"]
    E --> F["Änderungsstichtag aktualisieren"]
    F --> G["Aktuellen Fahrgestellstatus aktualisieren"]
    G --> H["Verantwortliche und nächste Wiedervorlage aktualisieren"]
    H --> I["Aktualisierte Version speichern"]
    I --> J["Vorversion zur Nachverfolgung aufbewahren"]
```

### 29. Zu steuernde Projekte auswählen

```mermaid
graph LR
    A["Fahrgestellübersicht auslesen"] --> B["Bestellte Projekte herausfiltern"]
    B --> C["Stornierte Bestellungen ausschließen"]
    C --> D["Endgültig abgeschlossene Projekte ausschließen"]
    D --> E{"Fahrgestell bereits im lokalen Lager"}
    E -- Ja --> F["Aus der Termin-Erinnerungsliste entfernen"]
    E -- Nein --> G{"Fahrgestell bereits im festgelegten externen Lager"}
    G -- Ja --> F
    G -- Nein --> H["In der Steuerungsliste behalten"]
    H --> I{"SOP liegt im kommenden Quartal"}
    I -- Ja --> J["Als Schwerpunkt überwachen"]
    I -- Nein --> K["Regulär überwachen"]
```

### 30. Lieferterminabweichung berechnen

```mermaid
graph LR
    A["Aktuelles SOP-Datum abrufen"] --> B["Aktuelles voraussichtliches Ankunftsdatum abrufen"]
    B --> C["Abweichung berechnen = SOP minus Ankunftsdatum"]
    C --> D{"Ergebnis der Abweichung"}
    D -- Positiv --> E["Fahrgestell trifft vor SOP ein"]
    D -- Null --> F["Fahrgestell trifft am SOP-Tag ein"]
    D -- Negativ --> G["Fahrgestell trifft nach SOP ein"]
    E --> H{"Mehr als 30 Tage zu früh"}
    H -- Nein --> I["In der Regel akzeptabel; weiter beobachten"]
    H -- Ja --> J["Lager- und Kapitalbindung bewerten"]
    G --> K{"Mindestens 14 Tage verspätet"}
    K -- Nein --> L["Prüfen, ob die Produktion den Termin auffangen kann"]
    K -- Ja --> M["Schwerwiegende Verspätung eskalieren"]
```

### 31. Lieferterminrisiken einstufen

```mermaid
graph LR
    A["Lieferterminabweichung berechnet"] --> B{"Liefertermin vom Lieferanten bestätigt"}
    B -- Nein --> C["Rotes Risiko"]
    B -- Ja --> D{"SOP bereits beeinträchtigt"}
    D -- Ja --> C
    D -- Nein --> E{"Verspätung von mehr als 14 Tagen"}
    E -- Ja --> F["Oranges Risiko"]
    E -- Nein --> G{"Mehr als 30 Tage zu frühe Lieferung"}
    G -- Ja --> F
    G -- Nein --> H{"Änderungsstichtag steht kurz bevor"}
    H -- Ja --> I["Gelbes Risiko"]
    H -- Nein --> J["Grünes Risiko"]
    C --> K["Sofort eskalieren und Alternativplan erstellen"]
    F --> L["Schriftliche Korrekturmaßnahme und engmaschige Nachverfolgung"]
    I --> M["Schriftlich bestätigen und nächsten Termin setzen"]
    J --> N["Wöchentlich weiter überwachen"]
```

### 32. Liefertermin beim Lieferanten nachverfolgen und anpassen

```mermaid
graph LR
    A["Fahrgestell mit gewünschter Vor- oder Rückverlegung identifizieren"] --> B["Projekt- und Bestelldaten vorbereiten"]
    B --> C["Aktuelle SOP und Liefertermin nennen"]
    C --> D["Neuen gewünschten Liefertermin nennen"]
    D --> E["Schriftliche Anfrage an Lieferanten senden"]
    E --> F{"Lieferant stimmt zu"}
    F -- Ja --> G["Schriftliche Bestätigung einholen"]
    G --> H["Übersicht und erforderliche SAP-Felder aktualisieren"]
    F -- Nein --> I["Frühestmöglichen Termin und Begründung anfordern"]
    I --> J["Auswirkung auf die Produktion bewerten"]
    J --> K{"Projekt stimmt zu"}
    K -- Ja --> L["Freigegebenen Termin dokumentieren"]
    K -- Nein --> M["Management informieren und Alternativen prüfen"]
    L --> H
    M --> N["Bis zum Abschluss weiterverfolgen"]
```

### 33. Änderungsstichtag steuern

```mermaid
graph LR
    A["Änderungsstichtag des Lieferanten abrufen"] --> B["Verbleibende Tage berechnen"]
    B --> C{"Technische Fragen noch offen"}
    C -- Nein --> D["Konfiguration als eingefroren kennzeichnen"]
    C -- Ja --> E{"Stichtag steht kurz bevor"}
    E -- Nein --> F["Interne Entscheidungsfrist setzen"]
    F --> G["Bestätigung von Projekt und Technik nachverfolgen"]
    E -- Ja --> H["Sofortige Eskalation senden"]
    H --> I["Schnelle Entscheidung oder schriftliche Mitzeichnung organisieren"]
    I --> J{"Entscheidung vor Stichtag möglich"}
    J -- Ja --> K["Änderung formell beim Lieferanten einreichen"]
    J -- Nein --> L["Kosten- und Terminrisiko nach Fristablauf bewerten"]
    K --> M["Überarbeitete Unterlagen und Bestätigung einholen"]
    L --> N["Management entscheidet über Annahme oder Ablehnung der Änderung"]
```

### 34. Konfigurationsänderung nach Bestellung steuern

```mermaid
graph LR
    A["Antrag auf Konfigurationsänderung erhalten"] --> B["Antragsteller, Datum und Grund erfassen"]
    B --> C["Aktuelle und gewünschte Konfiguration dokumentieren"]
    C --> D["Technische Machbarkeit bewerten"]
    D --> E["Umsetzbarkeit durch Lieferanten bewerten lassen"]
    E --> F["Änderungskosten vom Lieferanten anfordern"]
    F --> G["Auswirkung auf Liefertermin erläutern lassen"]
    G --> H["Auswirkung auf GSR und Zulassung bewerten"]
    H --> I{"Projekt und Technik stimmen zu"}
    I -- Nein --> J["Schriftlich ablehnen und Vorgang schließen"]
    I -- Ja --> K["Überarbeitete Bestellunterlagen einholen"]
    K --> L["SAP-Bestellung ändern"]
    L --> M["Erneute Freigabe durchführen"]
    M --> N["Änderung dem Lieferanten formell bestätigen"]
    N --> O["Überarbeitete AB einholen"]
    O --> P["Übersicht und Projektakte aktualisieren"]
```

[← Zurück zum Verzeichnis](../README.md)
