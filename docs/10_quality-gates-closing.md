# 第十部分：质量门与快速检查

> **流程目标**：在关键承诺点前阻止不完整、不一致或未经授权的业务进入下一阶段。  
> **主要责任角色**：各质量门责任人。  
> **关键控制**：未通过即停止、修正后重新验证、例外必须书面批准。

<a id="p45"></a>

## 45. 七个质量门总流程

```mermaid
graph LR
    A["QG1 询价资料完整"] --> B["QG2 报价技术商务一致"]
    B --> C["QG3 订购资料审核通过"]
    C --> D["QG4 SAP订单和审批完成"]
    D --> E["QG5 AB审核无未关闭偏差"]
    E --> F["QG6 到货质量正式放行"]
    F --> G["QG7 资料归档和风险关闭"]
    A -- 不通过 --> A1["补齐资料后重新检查"]
    B -- 不通过 --> B1["供应商修订报价"]
    C -- 不通过 --> C1["供应商修订订购资料"]
    D -- 不通过 --> D1["禁止发送正式订单"]
    E -- 不通过 --> E1["修订AB或批准偏差"]
    F -- 不通过 --> F1["整改和复检"]
    G -- 不通过 --> G1["项目保持待办状态"]
```

<a id="p46"></a>

## 46. 下单前快速判断流程

```mermaid
graph LR
    A["准备创建采购订单"] --> B{"最终技术检查是否有效"}
    B -- 否 --> X["停止下单"]
    B -- 是 --> C{"最终报价是否有效"}
    C -- 否 --> X
    C -- 是 --> D{"订购资料是否无偏差"}
    D -- 否 --> X
    D -- 是 --> E{"供应商主体是否正确"}
    E -- 否 --> X
    E -- 是 --> F{"BANF和PSP是否正确"}
    F -- 否 --> X
    F -- 是 --> G{"价格和税码是否正确"}
    G -- 否 --> X
    G -- 是 --> H{"到货日期和地址是否批准"}
    H -- 否 --> X
    H -- 是 --> I["允许进入ME21N下单"]
```

<a id="p47"></a>

## 47. 订单发送前快速判断流程

```mermaid
graph LR
    A["准备向供应商发送订单"] --> B{"ME23N复核是否通过"}
    B -- 否 --> X["禁止发送"]
    B -- 是 --> C{"SAP审批是否完成"}
    C -- 否 --> X
    C -- 是 --> D{"签字文件是否完整"}
    D -- 否 --> X
    D -- 是 --> E{"订单号和项目是否正确"}
    E -- 否 --> X
    E -- 是 --> F{"到货日期和交付地址是否正确"}
    F -- 否 --> X
    F -- 是 --> G{"是否要求AB和生产排期"}
    G -- 否 --> X
    G -- 是 --> H{"是否包含持续GSR合规要求"}
    H -- 否 --> X
    H -- 是 --> I["允许发送正式订单"]
```

<a id="p48"></a>

## 48. 到货放行前快速判断流程

```mermaid
graph LR
    A["底盘已到货"] --> B{"项目和订单是否匹配"}
    B -- 否 --> X["暂停入库"]
    B -- 是 --> C{"VIN是否一致"}
    C -- 否 --> X
    C -- 是 --> D{"配置是否符合订单和AB"}
    D -- 否 --> Y["质量不放行"]
    D -- 是 --> E{"外观是否无运输损伤"}
    E -- 否 --> Y
    E -- 是 --> F{"随车和注册文件是否完整"}
    F -- 否 --> Y
    F -- 是 --> G{"SAP和总表是否更新"}
    G -- 否 --> H["补充系统数据"]
    H --> G
    G -- 是 --> I["质量放行并转生产"]
```

---

<a id="p49"></a>

## 49. 关键规则速查

```mermaid
graph LR
    A["交期差异=SOP-到货日期"] --> B["正数=早到"]
    A --> C["负数=晚到"]
    B --> D["超过+30天 评估推迟"]
    C --> E["低于或等于-14天 升级晚交风险"]
```

```mermaid
graph LR
    A["订单金额检查"] --> B["Offer=最终报价"]
    A --> C["Order=正式订购资料和SAP订单"]
    A --> D["Sale=客户订单中的底盘销售价"]
    B --> E["比较Offer与Order"]
    C --> E
    E --> F["比较Order与Sale"]
    D --> F
    F --> G{"Sale低于Order"}
    G -- 是 --> H["暂停并书面确认"]
    G -- 否 --> I["价格检查通过"]
```

```mermaid
graph LR
    A["底盘合规控制"] --> B["询价阶段写明GSR要求"]
    B --> C["订购资料阶段再次确认"]
    C --> D["正式订单写明持续可注册"]
    D --> E["AB审核确认状态"]
    E --> F["到货质量检查法规和文件"]
    F --> G["整车制造期间保持合规"]
```

---

<a id="p50"></a>

## 50. 结案状态

```mermaid
graph LR
    A["底盘质量放行"] --> B["交货单已归档"]
    B --> C["最终AB已归档"]
    C --> D["所有变更已关闭"]
    D --> E["注册文件状态明确"]
    E --> F["SAP附件完整"]
    F --> G["项目目录版本完整"]
    G --> H["底盘采购流程正式结案"]
```


---

[← 返回总目录](../README.md)

---

## Deutsch · Teil 10: Qualitätstore und Schnellprüfungen

> **Prozessziel:** Verhindern, dass unvollständige, widersprüchliche oder nicht freigegebene Vorgänge wichtige Verpflichtungspunkte passieren.<br>
> **Hauptverantwortlich:** Verantwortliche der jeweiligen Qualitätstore.<br>
> **Wichtige Kontrollen:** Bei Nichtbestehen stoppen, nach Korrektur erneut prüfen und Ausnahmen schriftlich freigeben lassen.

### 45. Gesamtprozess der sieben Qualitätstore

```mermaid
graph LR
    A["QG1 Anfrageunterlagen vollständig"] --> B["QG2 Angebot technisch und kaufmännisch konsistent"]
    B --> C["QG3 Bestellunterlagen geprüft und freigegeben"]
    C --> D["QG4 SAP-Bestellung und Freigabe abgeschlossen"]
    D --> E["QG5 AB geprüft; keine offene Abweichung"]
    E --> F["QG6 Wareneingang formal qualitätsfreigegeben"]
    F --> G["QG7 Unterlagen archiviert und Risiken geschlossen"]
    A -- Nicht bestanden --> A1["Unterlagen ergänzen und erneut prüfen"]
    B -- Nicht bestanden --> B1["Lieferant überarbeitet das Angebot"]
    C -- Nicht bestanden --> C1["Lieferant überarbeitet die Bestellunterlagen"]
    D -- Nicht bestanden --> D1["Formelle Bestellung nicht versenden"]
    E -- Nicht bestanden --> E1["AB korrigieren oder Abweichung freigeben"]
    F -- Nicht bestanden --> F1["Korrektur und erneute Prüfung durchführen"]
    G -- Nicht bestanden --> G1["Projekt als offen führen"]
```

### 46. Schnellprüfung vor der Bestellung

```mermaid
graph LR
    A["SAP-Bestellung anlegen"] --> B{"Abschließende technische Prüfung gültig"}
    B -- Nein --> X["Bestellung stoppen"]
    B -- Ja --> C{"Finales Angebot gültig"}
    C -- Nein --> X
    C -- Ja --> D{"Bestellunterlagen ohne Abweichung"}
    D -- Nein --> X
    D -- Ja --> E{"Lieferantenunternehmen korrekt"}
    E -- Nein --> X
    E -- Ja --> F{"BANF und PSP korrekt"}
    F -- Nein --> X
    F -- Ja --> G{"Preis und Steuerkennzeichen korrekt"}
    G -- Nein --> X
    G -- Ja --> H{"Ankunftsdatum und Adresse freigegeben"}
    H -- Nein --> X
    H -- Ja --> I["Bestellung in ME21N zulässig"]
```

### 47. Schnellprüfung vor Versand der Bestellung

```mermaid
graph LR
    A["Bestellung an Lieferanten versenden"] --> B{"ME23N-Prüfung bestanden"}
    B -- Nein --> X["Versand untersagt"]
    B -- Ja --> C{"SAP-Freigabe abgeschlossen"}
    C -- Nein --> X
    C -- Ja --> D{"Unterschriftsunterlagen vollständig"}
    D -- Nein --> X
    D -- Ja --> E{"Bestellnummer und Projekt korrekt"}
    E -- Nein --> X
    E -- Ja --> F{"Ankunftsdatum und Lieferadresse korrekt"}
    F -- Nein --> X
    F -- Ja --> G{"AB und Produktionsplanung angefordert"}
    G -- Nein --> X
    G -- Ja --> H{"Fortlaufende GSR-Konformität enthalten"}
    H -- Nein --> X
    H -- Ja --> I["Formelle Bestellung darf versendet werden"]
```

### 48. Schnellprüfung vor der Freigabe des Wareneingangs

```mermaid
graph LR
    A["Fahrgestell eingetroffen"] --> B{"Projekt und Bestellung stimmen überein"}
    B -- Nein --> X["Einlagerung aussetzen"]
    B -- Ja --> C{"VIN stimmt überein"}
    C -- Nein --> X
    C -- Ja --> D{"Konfiguration entspricht Bestellung und AB"}
    D -- Nein --> Y["Qualitätsfreigabe verweigern"]
    D -- Ja --> E{"Keine Transportschäden"}
    E -- Nein --> Y
    E -- Ja --> F{"Begleit- und Zulassungsunterlagen vollständig"}
    F -- Nein --> Y
    F -- Ja --> G{"SAP und Übersicht aktualisiert"}
    G -- Nein --> H["Systemdaten ergänzen"]
    H --> G
    G -- Ja --> I["Qualitätsfreigabe erteilen und an Produktion übergeben"]
```

### 49. Schnellreferenz wichtiger Regeln

```mermaid
graph LR
    A["Terminabweichung = SOP minus Ankunftsdatum"] --> B["Positiv = frühere Ankunft"]
    A --> C["Negativ = verspätete Ankunft"]
    B --> D["Mehr als +30 Tage: Verschiebung bewerten"]
    C --> E["Mindestens 14 Tage verspätet: Risiko eskalieren"]
```

```mermaid
graph LR
    A["Bestellwert prüfen"] --> B["Offer = finales Angebot"]
    A --> C["Order = formelle Unterlagen und SAP-Bestellung"]
    A --> D["Sale = Fahrgestell-Verkaufspreis im Kundenauftrag"]
    B --> E["Offer und Order vergleichen"]
    C --> E
    E --> F["Order und Sale vergleichen"]
    D --> F
    F --> G{"Sale niedriger als Order"}
    G -- Ja --> H["Stoppen und schriftlich bestätigen lassen"]
    G -- Nein --> I["Preisprüfung bestanden"]
```

```mermaid
graph LR
    A["Fahrgestell-Compliance steuern"] --> B["GSR-Anforderung bereits in der Anfrage angeben"]
    B --> C["In den Bestellunterlagen erneut bestätigen"]
    C --> D["Fortlaufende Zulassungsfähigkeit in der formellen Bestellung festhalten"]
    D --> E["Status in der AB prüfen"]
    E --> F["Gesetzliche Anforderungen und Dokumente bei Ankunft prüfen"]
    F --> G["Compliance während des Fahrzeugaufbaus aufrechterhalten"]
```

### 50. Abschlussstatus

```mermaid
graph LR
    A["Fahrgestell qualitätsfreigegeben"] --> B["Lieferschein archiviert"]
    B --> C["Finale AB archiviert"]
    C --> D["Alle Änderungen geschlossen"]
    D --> E["Status der Zulassungsunterlagen eindeutig"]
    E --> F["SAP-Anhänge vollständig"]
    F --> G["Projektordner und Versionen vollständig"]
    G --> H["Fahrgestellbeschaffung formell abgeschlossen"]
```

[← Zurück zum Verzeichnis](../README.md)
