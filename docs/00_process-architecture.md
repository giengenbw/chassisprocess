<a id="p01"></a>

## 1. 全生命周期总流程

```mermaid
graph LR
    A["收到项目或投标需求"] --> B["确认项目基本信息"]
    B --> C["整理技术规格和商务条件"]
    C --> D["向供应商询价"]
    D --> E["审核报价"]
    E -- 存在偏差 --> F["要求修订报价"]
    F --> E
    E -- 审核通过 --> G["制作底盘预算与预核算"]
    G --> H{"项目是否中标"}
    H -- 否 --> I["归档并关闭项目"]
    H -- 是 --> J["接收最终底盘技术检查"]
    J --> K["向供应商索取正式订购资料"]
    K --> L["审核订购资料"]
    L -- 存在偏差 --> M["技术或商务澄清"]
    M --> L
    L -- 审核通过 --> N["创建SAP采购订单"]
    N --> O["内部复核与审批"]
    O --> P["发送正式订单"]
    P --> Q["催收并审核订单确认AB"]
    Q --> R["交期和配置变更管控"]
    R --> S["底盘到货和入库"]
    S --> T["质量检查"]
    T -- 不放行 --> U["异常整改与复检"]
    U --> T
    T -- 放行 --> V["注册文件和项目资料闭环"]
```

---

<a id="p02"></a>

## 2. 采购角色协同流程

```mermaid
graph LR
    A["投标或项目需求方"] -- 提交需求和截止日期 --> B["底盘采购"]
    C["技术工程岗位"] -- 提交规格书/必选代码/禁用代码 --> B
    D["生产计划岗位"] -- 提交SOP和排产变化 --> B
    B -- 询价和澄清 --> E["底盘供应商"]
    E -- 报价/订购资料/AB/交期 --> B
    B -- 配置和价格确认 --> F["项目负责人"]
    B -- 采购订单审批 --> G["授权审批人"]
    B -- 到货信息 --> H["物流岗位"]
    H -- 收货和交货单 --> I["质量岗位"]
    I -- 检验结果 --> B
    B -- 异常整改要求 --> E
    I -- 放行 --> J["生产使用"]
```

---

<a id="c1"></a>

[← 返回总目录](../README.md)

---

## Deutsch

### Prozessarchitektur

### 1. End-to-End-Prozess über den gesamten Lebenszyklus

```mermaid
graph LR
    A["Projekt- oder Ausschreibungsbedarf erhalten"] --> B["Projektstammdaten bestätigen"]
    B --> C["Technische Spezifikationen und kaufmännische Bedingungen zusammenstellen"]
    C --> D["Angebot beim Lieferanten anfragen"]
    D --> E["Angebot prüfen"]
    E -- Abweichung vorhanden --> F["Überarbeitetes Angebot anfordern"]
    F --> E
    E -- Prüfung bestanden --> G["Fahrgestellbudget und Vorkalkulation erstellen"]
    G --> H{"Projekt gewonnen"}
    H -- Nein --> I["Unterlagen archivieren und Projekt schließen"]
    H -- Ja --> J["Abschließende technische Fahrgestellprüfung erhalten"]
    J --> K["Formelle Bestellunterlagen beim Lieferanten anfordern"]
    K --> L["Bestellunterlagen prüfen"]
    L -- Abweichung vorhanden --> M["Technische oder kaufmännische Klärung"]
    M --> L
    L -- Prüfung bestanden --> N["SAP-Bestellung anlegen"]
    N --> O["Interne Prüfung und Freigabe"]
    O --> P["Formelle Bestellung versenden"]
    P --> Q["Auftragsbestätigung AB nachverfolgen und prüfen"]
    Q --> R["Liefertermine und Konfigurationsänderungen steuern"]
    R --> S["Fahrgestell annehmen und einlagern"]
    S --> T["Qualitätsprüfung durchführen"]
    T -- Nicht freigegeben --> U["Abweichung beheben und erneut prüfen"]
    U --> T
    T -- Freigegeben --> V["Zulassungs- und Projektunterlagen abschließen"]
```

### 2. Zusammenarbeit der Beschaffungsrollen

```mermaid
graph LR
    A["Ausschreibungs- oder Projektanforderer"] -- Bedarf und Frist übermitteln --> B["Fahrgestellbeschaffung"]
    C["Technische Entwicklung"] -- Spezifikation, Pflicht- und Ausschlusscodes übermitteln --> B
    D["Produktionsplanung"] -- SOP und Änderungen der Produktionsplanung übermitteln --> B
    B -- Anfrage und Klärung --> E["Fahrgestelllieferant"]
    E -- Angebot, Bestellunterlagen, AB und Liefertermin --> B
    B -- Konfiguration und Preis bestätigen --> F["Projektleitung"]
    B -- SAP-Bestellung freigeben lassen --> G["Autorisierte Freigabeperson"]
    B -- Ankunftsinformation --> H["Logistik"]
    H -- Wareneingang und Lieferschein --> I["Qualität"]
    I -- Prüfergebnis --> B
    B -- Korrekturmaßnahme bei Abweichung --> E
    I -- Freigabe --> J["Produktion"]
```

[← Zurück zum Verzeichnis](../README.md)
