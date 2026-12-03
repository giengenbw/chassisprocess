# 第二部分：中标后采购准备

> **流程目标**：将中标方案转换为可执行、无歧义的正式订购基准。  
> **主要责任角色**：底盘采购；协同角色：项目、技术、供应商。  
> **关键控制**：最终技术检查、最终报价和订购资料三方一致。

<a id="p11"></a>

## 11. 中标后项目文件夹结构

```mermaid
graph LR
    A["确认项目中标"] --> B["创建正式采购主文件夹"]
    B --> C["01 最终技术检查"]
    B --> D["02 最终供应商报价"]
    B --> E["03 预算与预核算"]
    B --> F["04 正式订购资料"]
    B --> G["05 内部澄清"]
    B --> H["06 供应商澄清"]
    B --> I["07 签字订单"]
    B --> J["08 订单确认AB"]
    B --> K["09 交期与配置变更"]
    B --> L["10 到货与质量"]
    B --> M["11 注册文件"]
```

<a id="p12"></a>

## 12. 最终底盘技术检查接收流程

```mermaid
graph LR
    A["收到最终技术检查邮件"] --> B["确认项目和车辆"]
    B --> C["确认项目号和PSP"]
    C --> D["保存邮件和附件"]
    D --> E["复制最终报价"]
    E --> F["复制预算或预核算"]
    F --> G["比较最终检查与报价配置"]
    G --> H{"是否发现新增或取消配置"}
    H -- 是 --> I["向技术或项目负责人确认"]
    I --> J["记录确认结果"]
    J --> K["形成最终采购基准"]
    H -- 否 --> K
```

<a id="p13"></a>

## 13. 向供应商索取正式订购资料

```mermaid
graph LR
    A["形成最终采购基准"] --> B["准备供应商邮件"]
    B --> C["附加最终技术检查文件"]
    C --> D["写明车辆类型和项目号"]
    D --> E["写明目标到货日期"]
    E --> F["写明最终交付地址"]
    F --> G{"是否先送第三方改装商"}
    G -- 是 --> H["写明第一交付地址和后续运输责任"]
    G -- 否 --> I["写明直接交付地点"]
    H --> J["要求依据最终检查生成订购资料"]
    I --> J
    J --> K["写明持续注册和GSR合规要求"]
    K --> L["发送邮件"]
    L --> M["保存外发邮件"]
```

<a id="p14"></a>

## 14. 正式订购资料审核流程

```mermaid
graph LR
    A["收到正式订购资料"] --> B["核对车型和底盘参数"]
    B --> C["逐项核对技术代码"]
    C --> D["核对配置描述"]
    D --> E["核对数量"]
    E --> F["核对采购净价"]
    F --> G["核对一次性费用"]
    G --> H["核对到货日期"]
    H --> I["核对交付地址"]
    I --> J["核对付款条件"]
    J --> K["核对变更截止日期"]
    K --> L["核对GSR和注册要求"]
    L --> M{"是否与最终检查和报价一致"}
    M -- 否 --> N["建立差异清单"]
    N --> O["供应商修订订购资料"]
    O --> A
    M -- 是 --> P["批准进入SAP下单"]
```

---

<a id="c3"></a>

[← 返回总目录](../README.md)

---

## Deutsch

### Teil 2: Beschaffungsvorbereitung nach Zuschlag

**Prozessziel:** Den Zuschlag in eine ausführbare und eindeutige Bestellgrundlage überführen.<br>
**Hauptverantwortlich:** Fahrgestellbeschaffung; beteiligt: Projekt, Technik und Lieferant.<br>
**Wichtige Kontrolle:** Abschließende technische Prüfung, finales Angebot und Bestellunterlagen müssen übereinstimmen.

### 11. Projektordnerstruktur nach Zuschlag

```mermaid
graph LR
    A["Projektzuschlag bestätigen"] --> B["Offiziellen Hauptordner für die Beschaffung anlegen"]
    B --> C["01 Abschließende technische Prüfung"]
    B --> D["02 Finales Lieferantenangebot"]
    B --> E["03 Budget und Vorkalkulation"]
    B --> F["04 Formelle Bestellunterlagen"]
    B --> G["05 Interne Klärungen"]
    B --> H["06 Klärungen mit dem Lieferanten"]
    B --> I["07 Unterzeichnete Bestellung"]
    B --> J["08 Auftragsbestätigung AB"]
    B --> K["09 Liefertermine und Konfigurationsänderungen"]
    B --> L["10 Wareneingang und Qualität"]
    B --> M["11 Zulassungsunterlagen"]
```

### 12. Abschließende technische Fahrgestellprüfung erhalten

```mermaid
graph LR
    A["E-Mail mit abschließender technischer Prüfung erhalten"] --> B["Projekt und Fahrzeug bestätigen"]
    B --> C["Projekt-ID und PSP bestätigen"]
    C --> D["E-Mail und Anhänge speichern"]
    D --> E["Finales Angebot kopieren"]
    E --> F["Budget oder Vorkalkulation kopieren"]
    F --> G["Konfiguration der Prüfung mit dem Angebot vergleichen"]
    G --> H{"Neue oder entfallende Konfigurationen gefunden"}
    H -- Ja --> I["Mit Technik oder Projektleitung abstimmen"]
    I --> J["Ergebnis dokumentieren"]
    J --> K["Finale Beschaffungsgrundlage erstellen"]
    H -- Nein --> K
```

### 13. Formelle Bestellunterlagen beim Lieferanten anfordern

```mermaid
graph LR
    A["Finale Beschaffungsgrundlage erstellen"] --> B["E-Mail an den Lieferanten vorbereiten"]
    B --> C["Abschließende technische Prüfung anhängen"]
    C --> D["Fahrzeugtyp und Projekt-ID angeben"]
    D --> E["Gewünschtes Ankunftsdatum angeben"]
    E --> F["Endgültige Lieferadresse angeben"]
    F --> G{"Erstlieferung an einen externen Umrüster"}
    G -- Ja --> H["Erste Lieferadresse und anschließende Transportverantwortung angeben"]
    G -- Nein --> I["Direkten Lieferort angeben"]
    H --> J["Bestellunterlagen auf Basis der finalen Prüfung anfordern"]
    I --> J
    J --> K["Fortlaufende Zulassungs- und GSR-Konformität angeben"]
    K --> L["E-Mail senden"]
    L --> M["Gesendete E-Mail speichern"]
```

### 14. Formelle Bestellunterlagen prüfen

```mermaid
graph LR
    A["Formelle Bestellunterlagen erhalten"] --> B["Fahrzeugmodell und Fahrgestellparameter prüfen"]
    B --> C["Technische Codes einzeln abgleichen"]
    C --> D["Konfigurationsbeschreibung prüfen"]
    D --> E["Menge prüfen"]
    E --> F["Netto-Einkaufspreis prüfen"]
    F --> G["Einmalige Kosten prüfen"]
    G --> H["Ankunftsdatum prüfen"]
    H --> I["Lieferadresse prüfen"]
    I --> J["Zahlungsbedingungen prüfen"]
    J --> K["Änderungsstichtag prüfen"]
    K --> L["GSR- und Zulassungsanforderungen prüfen"]
    L --> M{"Mit finaler Prüfung und Angebot konsistent"}
    M -- Nein --> N["Abweichungsliste erstellen"]
    N --> O["Lieferant überarbeitet die Bestellunterlagen"]
    O --> A
    M -- Ja --> P["SAP-Bestellung freigeben"]
```

[← Zurück zum Verzeichnis](../README.md)
