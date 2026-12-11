---
title: Vorbereiten und Verwalten von Daten mit SQL
description: Erfahren Sie, wie Sie SQL-Abfragen in Coworker mithilfe von Data Distiller generieren, in der Vorschau anzeigen, optimieren, Fehler beheben und planen können.
keywords: Mitarbeiter, SQL, Data Distiller, Query Service, SQL-Datenvorbereitung, Abfrageplanung
solution: Experience Platform,CX Enterprise
source-git-commit: dbf7fcb4bef28ceee19b5e30feef5ff50ecb0988
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 3%
---
# Vorbereiten und Verwalten von Daten mit SQL

Bereiten Sie Ihre Adobe Experience Platform-Daten mit SQL unter Verwendung von Eingabeaufforderungen in natürlicher Sprache in Adobe CX Enterprise Coworker vor und verwalten Sie sie. Verwenden Sie die SQL-Datenvorbereitung, um [Distiller-Datenabfragen](https://experienceleague.adobe.com/de/docs/experience-platform/query/data-distiller/overview) in einer Konversation zu generieren, in der Vorschau anzuzeigen, zu optimieren, zu beheben und zu planen.

>[!AVAILABILITY]
>
>Die SQL-Datenvorbereitung in Coworker ist nur in begrenzter Verfügbarkeit verfügbar.

## Voraussetzungen {#prerequisites}

Bevor Sie die SQL-Datenvorbereitung in Coworker verwenden, stellen Sie Folgendes sicher:

- Eine Berechtigung für Data Distiller.
- Zugriff auf Kollegen.

## Erste Schritte {#get-started}

Öffnen Sie zunächst Coworker und geben Sie eine Anforderung in natürlicher Sprache ein, die die gewünschte SQL-Aufgabe oder das gewünschte Ergebnis beschreibt.

Sie können die Datensätze identifizieren, die Sie in Ihrer Anfrage verwenden möchten. Wenn zum Abschließen der Aufgabe zusätzliche Informationen erforderlich sind, kann ein Mitarbeiter weitere Fragen stellen, bevor er fortfährt.

Nachdem ein Mitarbeiter die SQL generiert oder aktualisiert hat, können Sie die Konversation fortsetzen, um eine Vorschau der Ergebnisse anzuzeigen, die Abfrage zu verfeinern, sie zu speichern oder sie für die wiederkehrende Ausführung zu planen.

Eine Anleitung zur Verwendung der Benutzeroberfläche für Kollegen finden Sie im Handbuch zur Benutzeroberfläche für Kollegen [1&rbrace;.](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide)

## Unterstützte Funktionen {#supported-capabilities}

Sie können SQL-Datenvorbereitung für die folgenden Aufgaben verwenden:

| Funktion | Beschreibung |
| --- | --- |
| **SQL-Authoring** | Generieren Sie SQL aus einer Beschreibung des Datenvorgangs, den Sie in natürlicher Sprache ausführen möchten. |
| **SQL-Optimierung** | Analysieren Sie eine vorhandene Data Distiller-Abfrage und optimieren Sie sie für die Leistung, während Sie ihre beabsichtigten Ergebnisse beibehalten. |
| **SQL-Fehlerdiagnose und -Korrektur** | Diagnostizieren Sie Fehler in einer vorhandenen SQL-Abfrage, erklären Sie die Grundursache und generieren Sie korrigierte SQL. |
| **Abfrageplanung und Warnhinweise** | Speichern und planen Sie Abfragen für die wiederkehrende Ausführung und konfigurieren Sie unterstützte Abfrage-Warnhinweise. |

## SQL-Abfragen vorbereiten und verwalten {#work-with-sql-data-preparation}

Kombinieren Sie die SQL-Datenvorbereitungsfunktionen in derselben Konversation mit Kollegen, um eine Abfrage zu verfeinern und für die wiederkehrende Ausführung zu planen.

Sie können zum Beispiel:

1. Beschreiben Sie das gewünschte Ergebnis und generieren Sie SQL.
2. Vorschau der Abfrageergebnisse
3. Verfeinern Sie die Abfrage oder stellen Sie Fragen zur generierten SQL.
4. Speichern Sie die Abfrage.
5. Planen Sie die Abfrage für die wiederkehrende Ausführung und konfigurieren Sie Warnhinweise.

Mitarbeiter können Folgefragen stellen, wenn zusätzliche Informationen erforderlich sind, z. B. um den entsprechenden Datensatz zu identifizieren oder die Zeitzone für einen Zeitplan zu bestätigen.

Eine Abfragevorschau gibt bis zu fünf Zeilen zurück. Informationen zum Ausführen von Abfragen und zum Arbeiten mit Abfragen direkt in Experience Platform finden Sie im Handbuch zur Benutzeroberfläche des Abfrage-Editors [.](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/user-guide)

<!-- To run a read-only query and retrieve more rows in Coworker, use [Execute Query](../data-insights/sql-execution.md). -->

![Eine Antwort eines Kollegen zeigt eine fünfzeilige Vorschau der SQL-Abfrageergebnisse und Optionen zum Speichern der Abfrage als Vorlage oder zum Planen ihrer wiederkehrenden Ausführung an.](../../assets/sql-data-prep/query-preview.png)

### SQL aus natürlicher Sprache generieren {#generate-sql}

Beschreiben Sie das Ergebnis der gewünschten Datenumwandlung und bitten Sie Ihren Kollegen, die entsprechende SQL zu generieren.

Um SQL aus den richtigen Daten zu generieren, kann ein Mitarbeiter die betroffenen Datensätze identifizieren und validieren. Wenn Ihre Anfrage nicht genügend Informationen bereitstellt, um den entsprechenden Datensatz zu identifizieren, kann ein Mitarbeiter vor dem Fortfahren Folgefragen stellen.

Beispiel:

> Hallo! Fassen Sie mithilfe von test_luma_web_events_1000 die Kundeninteraktionen nach Ereignistyp zusammen. Ereignistyp, Gesamtzahl der Ereignisse und Unique Customers anzeigen. Gibt eine Zeile pro Ereignistyp zurück und sortiert die Ergebnisse nach Unique Customers von der höchsten zur niedrigsten.

Ein Mitarbeiter gibt die generierte SQL zurück und kann die Abfrage ausführen, um eine Vorschau der Ergebnisse anzuzeigen.

![Eine Coworker-Antwort zeigt eine generierte SQL zur Zusammenfassung der Kundeninteraktion nach Ereignistyp, gefolgt von einer Tabellenvorschau der Gesamtzahl der Ereignisse und Unique Customers und einer Analyse der Ergebnisse.](../../assets/sql-data-prep/authoring-result.png)


### Vorhandene SQL optimieren {#optimize-sql}

Bitten Sie Ihren Kollegen, die SQL zu optimieren, um die Leistung einer bestehenden Data Distiller-Abfrage zu verbessern, ohne die beabsichtigten Ergebnisse zu ändern.

Sie können einen Mitarbeiter bitten, die Änderungen zu erläutern, die ursprüngliche und die optimierte SQL zu vergleichen und Validierungs- oder Abfrageplaninformationen anzugeben.

Beispiel:

> Optimieren Sie die folgende Abfrage für die Leistung von Data Distiller, während Sie genau dieselben Ergebnisse beibehalten. Erläutern Sie, was Sie geändert haben und warum die optimierte Abfrage logisch äquivalent ist.
>
> ```sql
> SELECT
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status,
>         COUNT(o.order_id) AS total_orders,
>         SUM(CAST(o.order_total AS DOUBLE)) AS total_revenue
> FROM test_luma_profiles_1000 p
> INNER JOIN test_luma_orders_1000 o
>         ON p.customer_id = o.customer_id
> GROUP BY
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status
> ORDER BY total_revenue DESC;
> ```
>
> Senden Sie mir die vollständige Antwort, insbesondere die ursprüngliche SQL, optimierte SQL, Erklärung der Gleichwertigkeit und alle EXPLAIN-/Validierungsergebnisse.

Wenn die bereitgestellte Abfrage bereits optimiert wurde, kann ein Mitarbeiter feststellen, dass keine Änderung erforderlich ist, und seine Bewertung erläutern.

![Antwort eines Mitarbeiters, der eine vorhandene SQL-Abfrage zur Optimierung analysiert und erklärt, dass keine Änderungen erforderlich sind, mit Ergebnissen des Abfrageplans und einer Gleichwertigkeitsbewertung.](../../assets/sql-data-prep/optimize-query.png)

Die über die SQL-Authoring-Funktion generierte SQL ist bereits optimiert. Es ist nicht erforderlich, neu generierte SQL zur Optimierung separat einzureichen.

Informationen zur SQL-Syntax und zu unterstützten Befehlen finden Sie in der [SQL-Referenz zum Abfrage-Service](https://experienceleague.adobe.com/en/docs/experience-platform/query/sql/overview).

### SQL-Fehler diagnostizieren und beheben {#diagnose-sql-errors}

Wenn eine vorhandene Abfrage fehlschlägt, bitten Sie den Mitarbeiter, die Ursache zu identifizieren und die SQL zu korrigieren.

Ein Mitarbeiter analysiert die Abfrage, identifiziert die Fehlerursache, erklärt das Problem und liefert korrigierte SQL-Daten.

Beispiel:

> Hallo! Die folgende Abfrage schlägt fehl. Diagnostizieren Sie den Fehler, erklären Sie die Grundursache und stellen Sie eine korrigierte Abfrage bereit:
>
> ```sql
> SELECT
>         o.order_id,
>         o.product_id,
>         p.product_name,
>         o.order_total
> FROM test_luma_orders_1000 o
> JOIN test_luma_product_catalog_1000 p
>         ON o.productid = p.productid;
> ```
>
> Die korrigierte Abfrage sollte die entsprechenden Produkt-ID-Felder aus beiden Datensätzen verwenden.

Nachdem ein Mitarbeiter die Abfrage korrigiert hat, bitten Sie sie, die Abfrage auszuführen und die Ergebnisse in der Vorschau anzuzeigen.

![Antwort eines Kollegen, der einen SQL-Abfragefehler diagnostiziert, der durch falsche Produkt-ID-Feldnamen verursacht wurde, und korrigierte SQL bereitstellt, die die product_id-Felder verwendet.](../../assets/sql-data-prep/diagnose-error.png)

### Abfragen planen und Warnhinweise konfigurieren {#schedule-queries}

Nachdem Sie eine Abfrage generiert, korrigiert oder in der Vorschau angezeigt haben, setzen Sie das Gespräch fort, um die Abfrage zu speichern und für die wiederkehrende Ausführung zu planen.

Beispiel:

> Planen Sie die Ausführung dieser Abfrage jeden Tag um 6:00 Uhr. Warnhinweis konfigurieren, wenn die Abfrage fehlschlägt.

Wenn die erforderlichen Informationen fehlen oder mehrdeutig sind, stellt der Mitarbeiter vor der Erstellung des Zeitplans weitere Fragen. Beispielsweise können Sie aufgefordert werden, die Zeitzone zu bestätigen, die mit der angeforderten Ausführungszeit verbunden ist.

Nachdem Sie die erforderlichen Zeitplandetails bestätigt haben, gibt der Mitarbeiter eine Zusammenfassung der gespeicherten Abfragevorlage, des Zeitplans, der Zeitzone, des Status und der Fehlermeldung zurück.

![Antwort eines Kollegen, die eine geplante SQL-Abfrage bestätigt, einschließlich der gespeicherten Vorlage, des Zeitplans, der Zeitzone, des Enddatums, des Zeitplanstatus und des Fehlerwarnhinweises.](../../assets/sql-data-prep/schedule-query.png)

Detaillierte Informationen zu Abfragezeitplänen, Wiederholungseinstellungen, Ausgabedatensätzen und Warnhinweisen finden Sie unter [Abfragezeitpläne](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/query-schedules).

## Nächste Schritte {#next-steps}

<!-- To use your SQL queries in other Coworker workflows, see the following guides: -->

<!-- - [Execute Query in Coworker](../data-insights/sql-execution.md) to run read-only SQL queries and inspect the results. -->
<!-- - [Create an audience with SQL in Coworker](../audiences/create-audience.md) to define, create, and refresh audiences using data lake datasets. -->

Weitere Informationen zu den zugrunde liegenden Funktionen von Data Distiller und Query Service finden Sie in den folgenden Handbüchern:

- [Übersicht über Data Distiller](https://experienceleague.adobe.com/de/docs/experience-platform/query/data-distiller/overview)
- [Handbuch zur Benutzeroberfläche des Abfrage-Editors](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/user-guide)
- [Abfragepläne](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/query-schedules)
- [SQL-Referenz für Query Service](https://experienceleague.adobe.com/en/docs/experience-platform/query/sql/overview)
