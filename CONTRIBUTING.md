# 流程文件维护规则

1. 只修改与业务变化对应的模块文件。
2. 不删除历史控制点，除非流程负责人已批准。
3. Mermaid统一采用`graph LR`。
4. 节点文字统一使用双引号。
5. 不使用`%%{init}%%`、`classDef`、`style`或`linkStyle`。
6. 新增或修改流程后，在GitHub预览中验证渲染。
7. 在`CHANGELOG.md`记录版本、日期、变更内容和批准信息。

---

# Regeln für die Pflege der Prozessdokumente

1. Ändern Sie nur das Modul, das von der fachlichen Änderung betroffen ist.
2. Historische Kontrollpunkte dürfen nur mit Freigabe der Prozessverantwortlichen entfernt werden.
3. Verwenden Sie für Mermaid-Diagramme einheitlich `graph LR`.
4. Setzen Sie Knotentexte in doppelte Anführungszeichen.
5. Verwenden Sie nicht `%%{init}%%`, `classDef`, `style` oder `linkStyle`.
6. Prüfen Sie nach jeder Ergänzung oder Änderung die Darstellung in der GitHub-Vorschau.
7. Dokumentieren Sie Version, Datum, Änderung und Freigabe in der `CHANGELOG.md`.

## Zweisprachige Dokumentstruktur

- Stellen Sie in jedem Prozessdokument den vollständigen chinesischen Inhalt vor den vollständigen deutschen Inhalt.
- Übersetzen Sie Überschriften, Erläuterungen, Mermaid-Knoten und -Verbindungen sowie Tabellen und Checklisten.
- Wechseln Sie nicht absatzweise zwischen Chinesisch und Deutsch.
- Prüfen Sie, dass chinesische und deutsche Prozessdarstellungen dieselben Entscheidungen und Kontrollpunkte enthalten.
