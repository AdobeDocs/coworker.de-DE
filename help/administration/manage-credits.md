---
title: Verwalten von Guthaben in Kollegen
description: Erfahren Sie, wie Sie die Kreditnutzung anzeigen, monatliche Kreditlimits für Benutzende festlegen und Warnhinweise in Adobe CX Enterprise Coworker verstehen. Überwachen Sie den Verbrauch und kontrollieren Sie die Ausgaben für Ihr Unternehmen.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: cd35d1453d12adc8412fe50d20576fe71f6fe014
workflow-type: tm+mt
source-wordcount: '1462'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# Verwalten von Guthaben in Kollegen {#manage-credits}

Verwenden Sie das Kreditmanagement in Adobe CX Enterprise Coworker, um zu sehen, wie viele Guthaben Ihr Unternehmen und die einzelnen Benutzenden ausgeben, und um monatliche Kreditlimits für Benutzende festzulegen. Kreditlimits helfen Ihnen, die Nutzung durch Kollegen innerhalb Ihrer Lizenz zu halten.

>[!NOTE]
>
>Das Kreditmanagement wird allmählich eingeführt. Wenn **[!UICONTROL Credits]** in den **[!UICONTROL Admin-Einstellungen]** nicht angezeigt werden, verfügt Ihr Unternehmen noch nicht über diese.

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## Voraussetzungen {#before-you-begin}

Sie müssen ein Mitarbeiter-Administrator sein, um die Kreditnutzung anzeigen oder Kreditlimits festlegen zu können. Sie benötigen keine Adobe Experience Platform-Lizenz, um das Kreditmanagement nutzen zu können.

* Ihr Unternehmen muss über eine Coworker-Lizenz verfügen, die Credits enthält.
* Sie müssen **[!UICONTROL Systemadministrator]** für Ihre Organisation oder **[!UICONTROL Produktadministrator]** für [!DNL Adobe Experience Platform] in [!DNL Adobe Admin Console] sein. Weitere Informationen finden Sie unter [Zugriffssteuerung für Kollegen](./access-control.md#add-coworker-admins).

Benutzer, die keine Administratoren sind, sehen keine **[!UICONTROL Admin-Einstellungen]**.

## Funktionsweise des Kreditmanagements {#how-credits-work}

Jede Organisation verfügt über eine Gesamtzahl von Lizenzgutschriften für die Vertragslaufzeit. Mitarbeiter verwenden Guthaben so, wie Leute es verwenden. Das Kreditmanagement bietet den Administratoren die folgenden Kontrollen:

* **Sichtbarkeit:** Sehen Sie sich die lizenzierten, verbrauchten und verfügbaren Credits für Ihr Unternehmen, die Nutzung im Zeitverlauf und die Nutzung für jeden Benutzer an.
* **Limits:** Legen Sie für jeden Benutzer ein monatliches Kreditlimit fest.
* **Warnhinweise:** Benutzer und Administratoren erhalten Benachrichtigungen, sobald die Nutzung ein Limit erreicht.
* **Durchsetzung:** Wenn ein Benutzer ein Limit erreicht, blockiert ein Mitarbeiter neue Eingabeaufforderungen von diesem Benutzer, bis das Limit zurückgesetzt wird oder erhöht wird.

Grenzwerte sind standardmäßig deaktiviert. Bis zum Festlegen eines Limits ändert sich für Ihre Benutzer nichts. Kreditlimits gelten für einzelne Benutzer. Beschränkungen für Benutzergruppen sind noch nicht verfügbar.

## Offene Kreditverwaltung {#open-credit-management}

1. Öffnen Sie das Coworker-Erlebnis. Anweisungen finden Sie unter [Bei Kollegen anmelden](/help/chat/ui-guide.md#sign-in).
1. Öffnen Sie das Profilmenü und klicken Sie auf **[!UICONTROL Admin-Einstellungen]**.
1. Klicken Sie auf **[!UICONTROL Guthaben]**.

   Die Seite **[!UICONTROL Guthaben]** wird mit zwei Registerkarten geöffnet: **[!UICONTROL Übersicht]** und **[!UICONTROL Kreditnutzung]**.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## Kreditnutzung anzeigen {#view-credit-usage}

Verwenden Sie die Nutzungsansicht, um den Verbrauch für Ihr Unternehmen und für jeden Benutzer zu überwachen. Nutzungsdaten werden innerhalb von vier Stunden aktualisiert, sodass die neueste Aktivität möglicherweise noch nicht angezeigt wird.

1. [Kreditverwaltung öffnen](#open-credit-management).

   ![Seite „Guthaben“ mit Informationen zur Vertragsnutzung, zur Nutzung für den ausgewählten Zeitraum und zu Nutzungsdiagrammen.](./assets/credits-overview.png)

1. Klicken Sie auf **[!UICONTROL Übersicht]**.
1. Select : ein Gruppierungstyp aus dem ersten Dropdown-Menü, z. B. **[!UICONTROL Monat]**.
1. Verwenden Sie die Pfeile oder das zweite Dropdown-Menü, um einen Punkt zu Select.

   Alle Daten werden in UTC angegeben. Auf der Seite wird das Datum angezeigt, an dem die Daten durchlaufen werden.

1. Überprüfen Sie **[!UICONTROL Vertragsnutzung]**, die Ihre Nutzung für die gesamte Vertragslaufzeit anzeigt.

   * Eine Fortschrittsleiste zeigt die Guthaben an, die von Ihren gesamten Vertragskrediten verwendet wurden, z. B. 3.297 von 40.000 verwendeten Credits (8 %), und die verbleibenden Credits.
   * Ein Statusindikator zeigt an, ob Sie sich innerhalb Ihres Limits befinden, z. B. **[!UICONTROL innerhalb des Limits]**.
   * Die Datenquelle (**[!UICONTROL Lizenznutzung]**) und das Datum und die Uhrzeit der letzten Aktualisierung werden unter der Fortschrittsleiste angezeigt.

1. Überprüfen Sie die Zusammenfassungskarten für den ausgewählten Zeitraum.

   * **[!UICONTROL Gutschriften aus Verträgen]** zeigt die in Ihrem Vertrag enthaltenen Gutschriften mit dem Start- und Enddatum der Vertragslaufzeit an.
   * **[!UICONTROL Verwendet]** zeigt die im ausgewählten Zeitraum verwendeten Credits mit einem Vergleich zum vorherigen Zeitraum an.
   * **[!UICONTROL Rest]** zeigt die Guthaben an, die in Ihrem Vertrag verbleiben, einschließlich der täglichen durchschnittlichen Nutzung für den ausgewählten Zeitraum.

   Am Jahrestag des Lizenzstartdatums zurückgesetzte verbrauchte Gutschriften. Nicht verwendete Guthaben werden nicht übertragen.

1. Sehen Sie sich die Nutzungsdiagramme an.

   * **[!UICONTROL Kumulative Nutzung]** zeigt die laufenden Gesamtkredite an, die im ausgewählten Zeitraum verwendet wurden.
   * **[!UICONTROL Tägliche Nutzung]**: Zeigt die Guthaben an, die jeden Tag im ausgewählten Zeitraum verwendet werden. Eine gestrichelte Linie zeigt den täglichen Durchschnitt an.
   * **[!UICONTROL Monatssummen]** zeigen die Guthaben an, die in jedem Monat der Vertragslaufzeit verwendet werden. Select einen Monat, um es anzuzeigen. Der erste Monat kann nur einen Teil des Monats abdecken, wenn die Vertragslaufzeit zum Teil mitläuft.

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. Klicken Sie auf **[!UICONTROL Kreditnutzung]**.
1. Überprüfen Sie die Benutzertabelle.

   Auf der Seite werden das Datum, an dem die Nutzung zurückgesetzt wird, sowie das Datum und die Uhrzeit der letzten Aktualisierung der Beschränkungen angezeigt. Die Tabelle enthält die folgenden Spalten.

   * **[!UICONTROL Benutzer]** zeigt den Namen und die E-Mail-Adresse jedes Benutzers an. Klicken Sie auf die Spaltenüberschrift, um die Tabelle zu sortieren.
   * **[!UICONTROL Guthaben in diesem Monat]** Zeigt die Guthaben an, die der Benutzer in diesem Monat verwendet hat.
   * **[!UICONTROL Monatliches Limit]** zeigt das Limit des Benutzers an, oder **[!UICONTROL Kein Limit]**, wenn der Benutzer befreit ist.
   * **[!UICONTROL % des Limits]** zeigt den Prozentsatz des Limits an, das der Benutzer verwendet hat, mit einer Fortschrittsleiste.
   * **[!UICONTROL Status]** zeigt an, ob der Benutzer **[!UICONTROL aktiv]**, **[!UICONTROL inaktiv]** ist oder das Limit (**[!UICONTROL Limit erreicht]**) erreicht hat.

   Ein Zähler über der Tabelle zeigt an, wie viele Benutzer aufgelistet sind, z. B. 50 von 126. Um einen Benutzer zu finden, geben Sie in **[!UICONTROL Suchen]** einen Namen oder eine E-Mail-Adresse ein.

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

Um zu den Limiteinstellungen zu wechseln, klicken Sie auf der Registerkarte **[!UICONTROL Übersicht]** auf **[!UICONTROL Limits verwalten]**.

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>Die in „Mitarbeiter“ angezeigten Credits zählen nur Gutschriften für Kollegen. Die Gesamtzahl der KI-Credits bei [!DNL Adobe Experience Platform] Lizenznutzung umfasst auch Credits von anderen Agenten, z. B. denen in [!DNL Adobe Experience Manager]. Die beiden Zahlen unterscheiden sich aus diesem Grund.

## Monatliche Kreditlimits festlegen {#set-credit-limits}

Legen Sie ein monatliches Kreditlimit fest, um zu steuern, wie viele Guthaben jeder Benutzer ausgeben kann. Sie können Beschränkungen für einen Benutzer, eine Auswahl von Benutzern oder alle Benutzer festlegen. Die Limits werden zu Beginn jedes Kalendermonats (UTC) unabhängig von der Vertragslaufzeit zurückgesetzt. Die Registerkarte **[!UICONTROL Kreditnutzung]** zeigt das Datum des nächsten Zurücksetzens an.

1. [Kreditverwaltung öffnen](#open-credit-management).
1. Klicken Sie auf **[!UICONTROL Kreditnutzung]**.

   ![Registerkarte „Kreditverwendung“ mit der Benutzertabelle und den monatlichen Limits sowie der Schaltfläche „Limit für alle Benutzer festlegen“.](./assets/credit-usage.png)

   In der folgenden Tabelle sind Benutzer und technische (Service-)Konten aufgeführt, die Zugriff auf einen Mitarbeiter haben. Benutzende, die von der Zusammenarbeit blockiert werden, sind nicht berechtigt und erhalten keine Credits.

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select fordert die Benutzer auf, ein Limit für festzulegen.

   * Um einen Benutzer auszuwählen, klicken Sie auf das Bearbeitungssymbol in der Zeile für den Benutzer.
   * Um mehrere Benutzer auszuwählen, aktivieren Sie das Kontrollkästchen neben jedem Benutzer und klicken dann auf **[!UICONTROL Limit festlegen]**. Um Benutzer zu finden, geben Sie in **[!UICONTROL Suchen]** einen Namen oder eine E-Mail-Adresse ein.
   * Um alle Benutzer auszuwählen, klicken Sie auf **[!UICONTROL Limit für alle Benutzer festlegen]**.

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. Wählen Sie eine der folgenden Optionen aus.

   * **[!UICONTROL Empfohlenes Limit]:** Ein Mitarbeiter berechnet ein monatliches Limit für jede Benutzerin und jeden Benutzer. Weitere Informationen finden Sie unter [Berechnung des vorgeschlagenen Grenzwerts](#suggested-limit).
   * **[!UICONTROL Benutzerdefiniertes Limit]:** Geben Sie die Anzahl der Credits ein, die die ausgewählten Benutzer jeden Monat ausgeben können. Geben Sie beispielsweise 100 ein, um 50 ausgewählte Benutzer auf 100 Credits pro Monat zu begrenzen. Geben Sie 0 ein, damit ein Benutzer einen Kollegen öffnen kann, ihn jedoch daran hindert, Eingabeaufforderungen zu senden.
   * **[!UICONTROL Keine Beschränkung]:** Nehmen Sie die ausgewählten Benutzer von der Beschränkung aus. Ihre Verwendung wird weiterhin verfolgt. Verwenden Sie diese Option für Benutzer, die untersuchen müssen, was Kollegen tun können, z. B. Führungskräfte oder Administratoren.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. Überprüfen Sie die Zusammenfassung Ihrer Auswahl.
1. Klicken Sie auf **[!UICONTROL Übernehmen]**.

   Die Benutzerliste zeigt jetzt für jeden ausgewählten Benutzer das monatliche Limit an. Neue Benutzer erhalten das Standardlimit von ihrer ersten Verwendung, falls Sie eines festlegen.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### Wie die vorgeschlagene Grenze berechnet wird {#suggested-limit}

Das vorgeschlagene Limit dividiert die monatlich verfügbaren Credits durch die Anzahl der berechtigten Benutzer und rundet das Ergebnis auf die nächsten 100 Credits ab. Verfügbare Guthaben pro Monat sind die verbleibenden Guthaben für die aktuelle Vertragslaufzeit dividiert durch die im Vertrag verbleibenden Monate. Berechtigte Benutzende sind Benutzende, die Zugriff auf Kollegen haben und nicht davon befreit sind. Mitarbeiter berechnet den Vorschlag bei Vertragsverlängerung neu.

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## Grundlegendes zu Warnhinweisen und Einschränkungen {#alerts-and-enforcement}

Ein Mitarbeiter benachrichtigt Benutzer und Administratoren, wenn sich die Nutzung einem monatlichen Limit nähert, und erzwingt dieses Limit, wenn ein Benutzer es erreicht. Warnhinweise beginnen erst, nachdem Sie ein Limit festgelegt haben.

| Nutzung | Was Benutzer sehen | Was Administratoren erhalten |
| --- | --- | --- |
| 80 % oder 90 % des Limits | Eine Warnung über der Eingabeaufforderungsleiste und eine Benachrichtigung, einmal pro Schwellenwert und Monat. | Wenn der erste Benutzer in Ihrer Organisation 80 % erreicht, erhalten Admins eine sofortige Benachrichtigung. Spätere Benutzer werden in einer wöchentlichen Zusammenfassung angezeigt. |
| 100 % des Limits | Neue Eingabeaufforderungen werden blockiert. Die Eingabeaufforderungsleiste ist deaktiviert und es wird eine Meldung angezeigt, an wen sich der Kontakt wenden soll. | Die wöchentliche Zusammenfassung enthält Benutzer, die ihr Limit erreicht haben. |

Berücksichtigen Sie Folgendes:

* Eine bereits gestartete Eingabeaufforderung wird immer beendet, auch wenn sie den Benutzer über das Limit hinaus führt. Ein Mitarbeiter prüft das Limit, bevor jede Eingabeaufforderung gestartet wird.
* Eine Sperre kann bis zu 20 Minuten nach Überschreiten des Limits durch Benutzende wirksam werden.
* Die wöchentliche Zusammenfassung wird am Montag um 09:00 UTC gesendet. Es zeigt die Anzahl der Benutzerinnen und Benutzer bei 80 % oder mehr des Limits an und die Anzahl bei 100 %, ohne individuelle Namen. Man kann weder Tag noch Zeit ändern.
* Benachrichtigungen werden an die Kanäle gesendet, die jede Person in ihren Benachrichtigungseinstellungen ausgewählt hat. Benutzende und Admins erhalten keine dedizierte E-Mail.
* Warnhinweise auf Organisationsebene, z. B. wenn Ihre gesamte Organisation 80 % ihrer lizenzierten Credits erreicht, sind noch nicht verfügbar.

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

Wenn ein Benutzer blockiert wird, kann er ein Dialogfeld öffnen, in dem die Administratoren Ihres Unternehmens mit ihren Namen und E-Mail-Adressen aufgeführt sind. Um den Benutzer fortfahren zu lassen, [erhöhen oder entfernen Sie sein monatliches Limit](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## Weitere Hilfe zu diesem Thema {#more-help}

* [Zugriffssteuerung für Kollegen](./access-control.md)
* [Audit-Mitarbeiter-Ereignisse](./audit.md)
