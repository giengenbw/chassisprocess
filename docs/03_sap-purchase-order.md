# 第三部分：SAP采购订单

> **流程目标**：在SAP中建立准确、获批且可审计的采购承诺。  
> **主要责任角色**：底盘采购；审批角色：授权审批人。  
> **关键控制**：供应商主体、BANF/PSP、价格、税码、交期、地址及文本。

<a id="p15"></a>

## 15. SAP下单前数据准备流程

```mermaid
graph LR
    A["取得项目号和PSP"] --> B["在CJ20N查找BANF"]
    B --> C["记录BANF号和位置号"]
    C --> D["退出CJ20N释放项目"]
    D --> E["确认供应商主体"]
    E --> F["确认正确分支机构"]
    F --> G["确认采购组织和采购组"]
    G --> H["确认工厂和物料号"]
    H --> I["确认数量和计量单位"]
    I --> J["确认净价/币种/价格单位"]
    J --> K["确认税码"]
    K --> L["确认到货日期"]
    L --> M["确认交付地址"]
    M --> N["确认付款条件"]
    N --> O["数据准备完成"]
```

<a id="p16"></a>

## 16. 供应商与分支机构选择流程

```mermaid
graph LR
    A["查看最终报价抬头"] --> B["确认开票和签约主体"]
    B --> C["查看供应商联系人地址"]
    C --> D["查看交付责任地区"]
    D --> E["在SAP搜索供应商"]
    E --> F{"出现多个分支机构"}
    F -- 是 --> G["逐一核对名称/地址/供应商号"]
    F -- 否 --> H["选择唯一供应商"]
    G --> I["选择与报价主体一致的分支"]
    H --> J["再次核对"]
    I --> J
    J --> K{"主体是否完全一致"}
    K -- 否 --> L["停止下单并澄清"]
    K -- 是 --> M["继续创建订单"]
```

<a id="p17"></a>

## 17. 到货日期确定流程

```mermaid
graph LR
    A["取得最新项目SOP"] --> B["计算标准需求日=SOP前14天"]
    B --> C["取得供应商可确认交期"]
    C --> D{"供应商交期是否满足需求日"}
    D -- 是 --> E["使用批准后的需求日或确认日"]
    D -- 否 --> F["计算晚交差异"]
    F --> G["通知项目负责人和生产计划"]
    G --> H{"生产是否接受该交期"}
    H -- 否 --> I["要求供应商提前或制定替代方案"]
    H -- 是 --> J["取得书面接受"]
    I --> K["记录升级和供应商承诺"]
    J --> L["使用批准后的交期"]
    K --> L
    E --> M["写入SAP Delivery date"]
    L --> M
```

<a id="p18"></a>

## 18. SAP订单创建主流程

```mermaid
graph LR
    A["进入ME21N"] --> B["引用BANF和位置号"]
    B --> C["选择采购订单类型"]
    C --> D["选择正确供应商"]
    D --> E["检查组织数据"]
    E --> F["检查物料和数量"]
    F --> G["录入净价和税码"]
    G --> H["录入到货日期"]
    H --> I["录入交付地址"]
    I --> J["维护外部抬头文本"]
    J --> K["维护内部头部备注"]
    K --> L["维护短文本"]
    L --> M["维护位置长文本"]
    M --> N["检查PSP和科目分配"]
    N --> O["检查付款条件"]
    O --> P["执行保存前复核"]
    P --> Q{"是否存在错误或警告"}
    Q -- 是 --> R["逐项修正"]
    R --> P
    Q -- 否 --> S["保存采购订单"]
    S --> T["记录4500开头的订单号"]
```

<a id="p19"></a>

## 19. SAP订单文本维护流程

```mermaid
graph LR
    A["维护外部抬头文本"] --> B["写明车辆或项目地点"]
    B --> C["写明项目号和PSP主编号"]
    C --> D["写明订单确认要求"]
    D --> E["写明交付或合规特别要求"]
    E --> F["维护内部头部备注"]
    F --> G["Offer 报价金额"]
    G --> H["Order 订单金额"]
    H --> I["Sale 销售金额"]
    I --> J["填写SOP"]
    J --> K["填写Delivery date"]
    K --> L["填写SOP调整说明"]
    L --> M["填写底盘交付后30天付款"]
    M --> N["维护短文本"]
    N --> O["项目地点 / 项目号 / PSP主编号"]
```

<a id="p20"></a>

## 20. Offer、Order、Sale价格检查流程

```mermaid
graph LR
    A["从最终报价取得Offer"] --> B["从订购资料取得Order"]
    B --> C["从客户订单取得Sale"]
    C --> D["比较Offer与Order"]
    D --> E{"Offer与Order是否一致"}
    E -- 否 --> F["查明配置变更/涨价/附加费"]
    E -- 是 --> G["比较Order与Sale"]
    F --> H["取得书面解释或批准"]
    H --> G
    G --> I{"Sale是否低于Order"}
    I -- 是 --> J["暂停订单并通知项目负责人"]
    J --> K["确认销售数据或批准亏损"]
    K --> L["记录决定"]
    I -- 否 --> M["价格检查通过"]
    L --> M
```

<a id="p21"></a>

## 21. SAP保存后复核与附件上传

```mermaid
graph LR
    A["ME21N保存成功"] --> B["自动系统邮件仅发内部邮箱"]
    B --> C["退出ME21N"]
    C --> D["进入ME23N"]
    D --> E["核对供应商和订单号"]
    E --> F["核对物料/数量/净价"]
    F --> G["核对税码/交期/地址"]
    G --> H["核对文本和PSP"]
    H --> I{"复核是否通过"}
    I -- 否 --> J["修改订单并重新复核"]
    J --> D
    I -- 是 --> K["上传最终报价"]
    K --> L["上传正式订购资料"]
    L --> M["上传最终技术检查"]
    M --> N["上传关键澄清邮件"]
    N --> O["更新底盘订单总表"]
```

---

<a id="c4"></a>

[← 返回总目录](../README.md)

---

## Deutsch · Teil 3: SAP-Bestellung

> **Prozessziel:** Eine korrekte, freigegebene und revisionsfähige Beschaffungsverpflichtung in SAP anlegen.<br>
> **Hauptverantwortlich:** Fahrgestellbeschaffung; Freigabe durch autorisierte Freigabeperson.<br>
> **Wichtige Kontrollen:** Lieferantenunternehmen, BANF/PSP, Preis, Steuerkennzeichen, Liefertermin, Adresse und Texte.

### 15. Daten vor der SAP-Bestellung vorbereiten

```mermaid
graph LR
    A["Projekt-ID und PSP ermitteln"] --> B["BANF in CJ20N suchen"]
    B --> C["BANF-Nummer und Positionsnummer erfassen"]
    C --> D["CJ20N schließen und Projekt freigeben"]
    D --> E["Lieferantenunternehmen bestätigen"]
    E --> F["Richtige Niederlassung bestätigen"]
    F --> G["Einkaufsorganisation und Einkäufergruppe bestätigen"]
    G --> H["Werk und Materialnummer bestätigen"]
    H --> I["Menge und Mengeneinheit bestätigen"]
    I --> J["Nettopreis, Währung und Preiseinheit bestätigen"]
    J --> K["Steuerkennzeichen bestätigen"]
    K --> L["Ankunftsdatum bestätigen"]
    L --> M["Lieferadresse bestätigen"]
    M --> N["Zahlungsbedingungen bestätigen"]
    N --> O["Datenvorbereitung abgeschlossen"]
```

### 16. Lieferant und Niederlassung auswählen

```mermaid
graph LR
    A["Kopf des finalen Angebots prüfen"] --> B["Rechnungs- und Vertragspartner bestätigen"]
    B --> C["Adresse des Lieferantenkontakts prüfen"]
    C --> D["Gebiet der Lieferverantwortung prüfen"]
    D --> E["Lieferanten in SAP suchen"]
    E --> F{"Mehrere Niederlassungen gefunden"}
    F -- Ja --> G["Name, Adresse und Lieferantennummer einzeln abgleichen"]
    F -- Nein --> H["Eindeutigen Lieferanten auswählen"]
    G --> I["Niederlassung passend zum Angebot auswählen"]
    H --> J["Erneut abgleichen"]
    I --> J
    J --> K{"Unternehmen vollständig identisch"}
    K -- Nein --> L["Bestellung stoppen und Sachverhalt klären"]
    K -- Ja --> M["Bestellung weiter anlegen"]
```

### 17. Ankunftsdatum festlegen

```mermaid
graph LR
    A["Aktuelle Projekt-SOP ermitteln"] --> B["Standardbedarfstag berechnen: SOP minus 14 Tage"]
    B --> C["Vom Lieferanten bestätigbaren Liefertermin einholen"]
    C --> D{"Liefertermin erfüllt Bedarfstag"}
    D -- Ja --> E["Freigegebenen Bedarfstag oder Bestätigungstag verwenden"]
    D -- Nein --> F["Verspätungsabweichung berechnen"]
    F --> G["Projektleitung und Produktionsplanung informieren"]
    G --> H{"Produktion akzeptiert den Termin"}
    H -- Nein --> I["Frühere Lieferung oder Alternativplan anfordern"]
    H -- Ja --> J["Schriftliche Zustimmung einholen"]
    I --> K["Eskalation und Lieferantenzusage dokumentieren"]
    J --> L["Freigegebenen Liefertermin verwenden"]
    K --> L
    E --> M["SAP-Feld Delivery date befüllen"]
    L --> M
```

### 18. SAP-Bestellung anlegen

```mermaid
graph LR
    A["ME21N öffnen"] --> B["BANF und Positionsnummer referenzieren"]
    B --> C["Bestellart auswählen"]
    C --> D["Richtigen Lieferanten auswählen"]
    D --> E["Organisationsdaten prüfen"]
    E --> F["Material und Menge prüfen"]
    F --> G["Nettopreis und Steuerkennzeichen erfassen"]
    G --> H["Ankunftsdatum erfassen"]
    H --> I["Lieferadresse erfassen"]
    I --> J["Externen Kopftext pflegen"]
    J --> K["Interne Kopfnotiz pflegen"]
    K --> L["Kurztext pflegen"]
    L --> M["Langtext der Position pflegen"]
    M --> N["PSP und Kontierung prüfen"]
    N --> O["Zahlungsbedingungen prüfen"]
    O --> P["Prüfung vor dem Speichern durchführen"]
    P --> Q{"Fehler oder Warnungen vorhanden"}
    Q -- Ja --> R["Einträge einzeln korrigieren"]
    R --> P
    Q -- Nein --> S["Bestellung speichern"]
    S --> T["Bestellnummer beginnend mit 4500 erfassen"]
```

### 19. Texte der SAP-Bestellung pflegen

```mermaid
graph LR
    A["Externen Kopftext pflegen"] --> B["Fahrzeug oder Projektstandort angeben"]
    B --> C["Projekt-ID und PSP-Hauptnummer angeben"]
    C --> D["Anforderungen an die Auftragsbestätigung nennen"]
    D --> E["Besondere Liefer- oder Compliance-Anforderungen nennen"]
    E --> F["Interne Kopfnotiz pflegen"]
    F --> G["Offer-Betrag"]
    G --> H["Order-Betrag"]
    H --> I["Sale-Betrag"]
    I --> J["SOP eintragen"]
    J --> K["Delivery date eintragen"]
    K --> L["SOP-Anpassung erläutern"]
    L --> M["Zahlung 30 Tage nach Fahrgestellanlieferung eintragen"]
    M --> N["Kurztext pflegen"]
    N --> O["Projektstandort / Projekt-ID / PSP-Hauptnummer"]
```

### 20. Offer-, Order- und Sale-Preis prüfen

```mermaid
graph LR
    A["Offer aus dem finalen Angebot übernehmen"] --> B["Order aus den Bestellunterlagen übernehmen"]
    B --> C["Sale aus dem Kundenauftrag übernehmen"]
    C --> D["Offer und Order vergleichen"]
    D --> E{"Offer und Order stimmen überein"}
    E -- Nein --> F["Konfigurationsänderung, Preiserhöhung oder Zuschlag klären"]
    E -- Ja --> G["Order und Sale vergleichen"]
    F --> H["Schriftliche Erläuterung oder Freigabe einholen"]
    H --> G
    G --> I{"Sale liegt unter Order"}
    I -- Ja --> J["Bestellung aussetzen und Projektleitung informieren"]
    J --> K["Verkaufsdaten oder freigegebenen Verlust bestätigen"]
    K --> L["Entscheidung dokumentieren"]
    I -- Nein --> M["Preisprüfung bestanden"]
    L --> M
```

### 21. Bestellung nach dem Speichern prüfen und Anhänge hochladen

```mermaid
graph LR
    A["ME21N-Speicherung erfolgreich"] --> B["Automatische System-E-Mail nur an internes Postfach"]
    B --> C["ME21N verlassen"]
    C --> D["ME23N öffnen"]
    D --> E["Lieferant und Bestellnummer prüfen"]
    E --> F["Material, Menge und Nettopreis prüfen"]
    F --> G["Steuerkennzeichen, Liefertermin und Adresse prüfen"]
    G --> H["Texte und PSP prüfen"]
    H --> I{"Prüfung bestanden"}
    I -- Nein --> J["Bestellung ändern und erneut prüfen"]
    J --> D
    I -- Ja --> K["Finales Angebot hochladen"]
    K --> L["Formelle Bestellunterlagen hochladen"]
    L --> M["Abschließende technische Prüfung hochladen"]
    M --> N["Wichtige Klärungs-E-Mails hochladen"]
    N --> O["Fahrgestell-Bestellübersicht aktualisieren"]
```

[← Zurück zum Verzeichnis](../README.md)
