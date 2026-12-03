# 第五部分：订单确认AB

> **流程目标**：验证供应商接受的商业与技术条件与采购订单一致。  
> **主要责任角色**：底盘采购。  
> **关键控制**：配置、价格、数量、交期、地址、付款条件及变更截止日。

<a id="p25"></a>

## 25. AB催收流程

```mermaid
graph LR
    A["正式订单发送"] --> B["登记发送日期"]
    B --> C["设置AB要求回复日期"]
    C --> D{"回复日前是否收到AB"}
    D -- 是 --> E["登记AB收到日期"]
    E --> F["进入AB审核"]
    D -- 否 --> G["发送第一次催收"]
    G --> H["设置下一跟进日期"]
    H --> I{"是否收到明确回复"}
    I -- 是 --> J["登记供应商承诺日期"]
    J --> K{"承诺日前是否收到"}
    K -- 是 --> E
    K -- 否 --> L["第二次催收并升级"]
    I -- 否 --> L
    L --> M["通知项目和采购管理"]
    M --> D
```

<a id="p26"></a>

## 26. AB完整审核流程

```mermaid
graph LR
    A["打开AB"] --> B["核对本方采购订单号"]
    B --> C["登记供应商订单号"]
    C --> D["登记短号/PIN/生产识别码"]
    D --> E["核对车辆型号"]
    E --> F["逐项核对技术代码"]
    F --> G["核对数量"]
    G --> H["核对净价和附加费"]
    H --> I["核对币种和付款条件"]
    I --> J["核对确认交期"]
    J --> K["核对交付地址"]
    K --> L["登记变更截止日期"]
    L --> M["核对GSR和注册状态"]
    M --> N{"是否存在任何偏差"}
    N -- 否 --> O["标记 已审核无偏差"]
    O --> P["上传SAP并更新总表"]
    N -- 是 --> Q["进入AB差异处理"]
```

<a id="p27"></a>

## 27. AB差异闭环流程

```mermaid
graph LR
    A["发现AB差异"] --> B{"差异类型"}
    B -- 技术配置 --> C["技术岗位评估"]
    B -- 价格 --> D["核对涨价/附加费/折扣"]
    B -- 交期 --> E["评估SOP和排产影响"]
    B -- 地址或付款 --> F["采购核对合同条件"]
    C --> G["形成处理决定"]
    D --> G
    E --> G
    F --> G
    G --> H["向供应商发送差异清单"]
    H --> I["要求修订AB或书面解释"]
    I --> J["收到修订AB"]
    J --> K["重新完整审核"]
    K --> L{"差异是否关闭"}
    L -- 否 --> A
    L -- 是 --> M["上传最终AB和澄清记录"]
```

---

<a id="c6"></a>

[← 返回总目录](../README.md)

---

## Deutsch

### Teil 5: Auftragsbestätigung AB

**Prozessziel:** Sicherstellen, dass die vom Lieferanten bestätigten kaufmännischen und technischen Bedingungen mit der Bestellung übereinstimmen.<br>
**Hauptverantwortlich:** Fahrgestellbeschaffung.<br>
**Wichtige Kontrollen:** Konfiguration, Preis, Menge, Liefertermin, Lieferadresse, Zahlungsbedingungen und Änderungsstichtag.

### 25. Auftragsbestätigung AB nachverfolgen

```mermaid
graph LR
    A["Formelle Bestellung versendet"] --> B["Versanddatum erfassen"]
    B --> C["Antwortfrist für AB festlegen"]
    C --> D{"AB bis zur Frist erhalten"}
    D -- Ja --> E["Eingangsdatum der AB erfassen"]
    E --> F["AB-Prüfung starten"]
    D -- Nein --> G["Erste Erinnerung senden"]
    G --> H["Nächsten Nachverfolgungstermin festlegen"]
    H --> I{"Eindeutige Rückmeldung erhalten"}
    I -- Ja --> J["Vom Lieferanten zugesagten Termin erfassen"]
    J --> K{"Bis zum zugesagten Termin erhalten"}
    K -- Ja --> E
    K -- Nein --> L["Zweite Erinnerung senden und eskalieren"]
    I -- Nein --> L
    L --> M["Projekt und Beschaffungsleitung informieren"]
    M --> D
```

### 26. Auftragsbestätigung vollständig prüfen

```mermaid
graph LR
    A["AB öffnen"] --> B["Eigene SAP-Bestellnummer abgleichen"]
    B --> C["Lieferanten-Bestellnummer erfassen"]
    C --> D["Kurznummer, PIN und Produktionskennung erfassen"]
    D --> E["Fahrzeugmodell prüfen"]
    E --> F["Technische Codes einzeln abgleichen"]
    F --> G["Menge prüfen"]
    G --> H["Nettopreis und Zuschläge prüfen"]
    H --> I["Währung und Zahlungsbedingungen prüfen"]
    I --> J["Bestätigten Liefertermin prüfen"]
    J --> K["Lieferadresse prüfen"]
    K --> L["Änderungsstichtag erfassen"]
    L --> M["GSR- und Zulassungsstatus prüfen"]
    M --> N{"Abweichungen vorhanden"}
    N -- Nein --> O["Als geprüft und ohne Abweichung kennzeichnen"]
    O --> P["In SAP hochladen und Übersicht aktualisieren"]
    N -- Ja --> Q["Abweichungsbearbeitung der AB starten"]
```

### 27. Abweichungen der AB abschließen

```mermaid
graph LR
    A["Abweichung in der AB feststellen"] --> B{"Abweichungstyp"}
    B -- Technische Konfiguration --> C["Durch Technik bewerten lassen"]
    B -- Preis --> D["Preiserhöhung, Zuschläge und Rabatte prüfen"]
    B -- Liefertermin --> E["Auswirkung auf SOP und Produktionsplanung bewerten"]
    B -- Adresse oder Zahlung --> F["Vertragsbedingungen durch Beschaffung prüfen"]
    C --> G["Entscheidung zur Behandlung treffen"]
    D --> G
    E --> G
    F --> G
    G --> H["Abweichungsliste an den Lieferanten senden"]
    H --> I["Überarbeitete AB oder schriftliche Erläuterung anfordern"]
    I --> J["Überarbeitete AB erhalten"]
    J --> K["Vollständige Prüfung wiederholen"]
    K --> L{"Abweichung geschlossen"}
    L -- Nein --> A
    L -- Ja --> M["Finale AB und Klärungsnachweise hochladen"]
```

[← Zurück zum Verzeichnis](../README.md)
