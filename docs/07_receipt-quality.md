# 第七部分：到货、入库与质量

> **流程目标**：确保实际到货底盘身份、配置、状态和文件符合订购要求。  
> **主要责任角色**：物流与质量；采购负责供应商异常闭环。  
> **关键控制**：VIN匹配、系统数据、质量放行和不合格整改。

<a id="p35"></a>

## 35. 到货识别与总表更新流程

```mermaid
graph LR
    A["收到物流到货通知"] --> B["查看交货单和车辆信息"]
    B --> C["根据供应商订单号匹配"]
    C --> D["根据项目号或地点复核"]
    D --> E["根据VIN最终确认"]
    E --> F{"是否唯一匹配"}
    F -- 否 --> G["暂停入库并澄清身份"]
    G --> C
    F -- 是 --> H["状态改为已到库"]
    H --> I["录入实际到货日期"]
    I --> J["录入VIN"]
    J --> K["更新最后修改周次"]
    K --> L["保存交货单PDF"]
```

<a id="p36"></a>

## 36. SAP到货主数据维护流程

```mermaid
graph LR
    A["取得底盘物料号"] --> B["使用MM03查询物料"]
    B --> C["查看变更信息"]
    C --> D{"是否需要扩展分类视图"}
    D -- 是 --> E["按授权使用MM01"]
    D -- 否 --> F["进入现有分类信息"]
    E --> F
    F --> G["维护VIN"]
    G --> H["维护供应商订单号"]
    H --> I["维护项目归属"]
    I --> J["维护客户提供或自有属性"]
    J --> K["从项目系统查询程序号"]
    K --> L["录入程序号和地点信息"]
    L --> M["交叉核对"]
    M --> N["保存"]
```

<a id="p37"></a>

## 37. 到货质量检查流程

```mermaid
graph LR
    A["底盘完成入库登记"] --> B["向质量岗位发送检查通知"]
    B --> C["附加交货单和订购基准"]
    C --> D["核对VIN"]
    D --> E["核对车型和技术配置"]
    E --> F["核对AB确认配置"]
    F --> G["检查外观和运输损伤"]
    G --> H["检查随车文件"]
    H --> I["检查法规和注册要求"]
    I --> J{"是否全部符合"}
    J -- 是 --> K["质量放行"]
    K --> L["更新总表和项目状态"]
    J -- 否 --> M["创建不放行记录"]
```

<a id="p38"></a>

## 38. 质量不放行异常处理流程

```mermaid
graph LR
    A["质量不放行"] --> B["取得明确异常描述"]
    B --> C{"异常类别"}
    C -- 配置缺失 --> D["核对订单和AB责任"]
    C -- 错误配置 --> E["核对供应商生产偏差"]
    C -- 运输损伤 --> F["核对物流责任和照片"]
    C -- 文件缺失 --> G["要求补充文件"]
    C -- 系统数据错误 --> H["内部修正主数据"]
    D --> I["汇总证据"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["向供应商发出书面异常通知"]
    J --> K["明确整改措施/责任/期限/费用"]
    K --> L["执行整改或补件"]
    L --> M["质量复检"]
    M --> N{"是否通过"}
    N -- 否 --> J
    N -- 是 --> O["正式放行并关闭异常"]
```

---

<a id="c8"></a>

[← 返回总目录](../README.md)

---

## Deutsch

### Teil 7: Wareneingang, Einlagerung und Qualität

**Prozessziel:** Sicherstellen, dass Identität, Konfiguration, Status und Unterlagen des gelieferten Fahrgestells den Bestellanforderungen entsprechen.<br>
**Hauptverantwortlich:** Logistik und Qualität; die Beschaffung schließt Lieferantenabweichungen.<br>
**Wichtige Kontrollen:** VIN-Abgleich, Systemdaten, Qualitätsfreigabe und Korrektur von Nichtkonformitäten.

### 35. Wareneingang identifizieren und Übersicht aktualisieren

```mermaid
graph LR
    A["Ankunftsmeldung der Logistik erhalten"] --> B["Lieferschein und Fahrzeuginformation prüfen"]
    B --> C["Mit Lieferanten-Bestellnummer abgleichen"]
    C --> D["Mit Projekt-ID oder Standort gegenprüfen"]
    D --> E["Mit VIN abschließend bestätigen"]
    E --> F{"Eindeutig zugeordnet"}
    F -- Nein --> G["Einlagerung aussetzen und Identität klären"]
    G --> C
    F -- Ja --> H["Status auf eingelagert setzen"]
    H --> I["Tatsächliches Ankunftsdatum erfassen"]
    I --> J["VIN erfassen"]
    J --> K["Kalenderwoche der letzten Änderung aktualisieren"]
    K --> L["Lieferschein als PDF speichern"]
```

### 36. SAP-Stammdaten bei Wareneingang pflegen

```mermaid
graph LR
    A["Fahrgestellmaterialnummer ermitteln"] --> B["Material mit MM03 anzeigen"]
    B --> C["Änderungsinformationen prüfen"]
    C --> D{"Klassensicht erweitern"}
    D -- Ja --> E["MM01 gemäß Berechtigung verwenden"]
    D -- Nein --> F["Vorhandene Klassifizierungsdaten öffnen"]
    E --> F
    F --> G["VIN pflegen"]
    G --> H["Lieferanten-Bestellnummer pflegen"]
    H --> I["Projektzuordnung pflegen"]
    I --> J["Kundenbeistellung oder Eigentum pflegen"]
    J --> K["Programmnummer im Projektsystem suchen"]
    K --> L["Programmnummer und Standort eintragen"]
    L --> M["Daten gegenprüfen"]
    M --> N["Speichern"]
```

### 37. Qualitätsprüfung bei Ankunft

```mermaid
graph LR
    A["Wareneingang des Fahrgestells erfasst"] --> B["Qualität über die Prüfung informieren"]
    B --> C["Lieferschein und Bestellgrundlage beifügen"]
    C --> D["VIN prüfen"]
    D --> E["Fahrzeugmodell und technische Konfiguration prüfen"]
    E --> F["Konfiguration mit AB abgleichen"]
    F --> G["Äußeren Zustand und Transportschäden prüfen"]
    G --> H["Mitgelieferte Dokumente prüfen"]
    H --> I["Gesetzliche und Zulassungsanforderungen prüfen"]
    I --> J{"Alle Anforderungen erfüllt"}
    J -- Ja --> K["Qualitätsfreigabe erteilen"]
    K --> L["Übersicht und Projektstatus aktualisieren"]
    J -- Nein --> M["Sperrvermerk erstellen"]
```

### 38. Abweichung bei verweigerter Qualitätsfreigabe behandeln

```mermaid
graph LR
    A["Qualitätsfreigabe verweigert"] --> B["Abweichung eindeutig beschreiben"]
    B --> C{"Abweichungskategorie"}
    C -- Fehlende Konfiguration --> D["Verantwortung anhand Bestellung und AB prüfen"]
    C -- Falsche Konfiguration --> E["Produktionsabweichung des Lieferanten prüfen"]
    C -- Transportschaden --> F["Logistikverantwortung und Fotos prüfen"]
    C -- Fehlende Dokumente --> G["Dokumente nachfordern"]
    C -- Falsche Systemdaten --> H["Stammdaten intern korrigieren"]
    D --> I["Nachweise zusammenstellen"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["Schriftliche Abweichungsmeldung an Lieferanten senden"]
    J --> K["Maßnahme, Verantwortung, Frist und Kosten festlegen"]
    K --> L["Korrektur oder Nachlieferung durchführen"]
    L --> M["Erneute Qualitätsprüfung durchführen"]
    M --> N{"Prüfung bestanden"}
    N -- Nein --> J
    N -- Ja --> O["Formell freigeben und Abweichung schließen"]
```

[← Zurück zum Verzeichnis](../README.md)
