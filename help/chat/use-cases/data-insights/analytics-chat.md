---
title: Erste Schritte mit dem Analysieren von Daten mit dem Coworker Chat
description: Richten Sie Adobe CX Enterprise Coworker Chat ein, um Customer Journey Analytics- oder Adobe Analytics-Daten zu analysieren, und folgen Sie dann einem Beispiel, das zu einem Abbruch bei Kunden führt.
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: ecab23a3f926ad159a9f02e65e37b3cdcf8dcb23
workflow-type: tm+mt
source-wordcount: '2208'
ht-degree: 4%
---
# Erste Schritte mit der Datenanalyse mit dem Coworker Chat

Richten Sie Adobe CX Enterprise Coworker Chat ein, um Ihre Customer Journey Analytics-Datenansichten oder Adobe Analytics Report Suites zu analysieren, und folgen Sie dann einem Arbeitsbeispiel. Einen Überblick darüber, was Sie mit dem Coworker Chat tun können, einschließlich Anwendungsfällen, Fähigkeiten und Best Practices, finden Sie unter [Analysieren von Daten mit dem Coworker Chat](/help/chat/use-cases/data-insights/analytics-overview.md). Informationen zur Verwendung von Coworker in einem Chat-Panel in Customer Journey Analytics Analysis Workspace finden Sie stattdessen unter [Verwenden des produktinternen Erlebnisses für Coworker](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/coworker) im Customer Journey Analytics-Handbuch.

Bevor Sie beginnen, machen Sie sich mit der Oberfläche und den Anpassungsoptionen für den Coworker Chat vertraut und stellen Sie dann sicher, dass Coworker mit Customer Journey Analytics oder Adobe Analytics und den relevanten Datenansichten oder Report Suites verbunden ist.

## Voraussetzungen

### Datenzugriff und Berechtigungen

Der Coworker Chat erbt Berechtigungen von Customer Journey Analytics oder Adobe Analytics. Sie können nur auf die Datenansichten, Report Suites, Dimensionen, Metriken und Segmente zugreifen, die Ihnen in Analysis Workspace zur Verfügung stehen.

### Schnittstellen- und Konfigurationsoptionen

Bevor Sie den Coworker Chat mit Ihren Customer Journey Analytics- oder Adobe Analytics-Daten verwenden, erfahren Sie, wie Sie sich anmelden und Konfigurationsoptionen für die folgenden Funktionen verwalten können:

* Chat-Eingaben
* Konversationen
* Marketplaces
* Integrations-Server
* Gedächtnis
* Plug-ins
* Skills
* Und mehr

Weitere Informationen finden Sie im Handbuch zur Benutzeroberfläche des [Coworker Chat](/help/chat/ui-guide.md).

## Überprüfen der Analytics-Integrationen

Der Coworker Chat stellt eine Verbindung zu Customer Journey Analytics und Adobe Analytics durch Integrationen her. Bevor Sie beginnen, stellen Sie sicher, dass die Integration für Ihr Produkt verbunden ist.

1. Wählen Sie in der linken Leiste [!UICONTROL **Anpassungen**] aus.

1. Select auf der Registerkarte [!UICONTROL **Integrationen**]. Vergewissern Sie sich dann, dass [!UICONTROL **cja-mcp**] und [!UICONTROL **aa-mcp**] in Ihrer Liste der verbundenen Server verfügbar sind.

   Verwenden Sie das Suchfeld, um die Liste der verfügbaren Integrationen schnell zu filtern.

   ![Die Registerkarte „Integrationen“ auf der Seite „Anpassungen“, gefiltert, um aa-mcp anzuzeigen](assets/coworker-mcp-aa.png)

1. (Bedingt) Wenn die Integration nicht aufgeführt ist, wählen Sie [!UICONTROL **Server hinzufügen**] aus, um sie hinzuzufügen.

   Weitere Informationen finden Sie unter [Verbinden eines Servers](/help/chat/ui-guide.md#server) im Handbuch „Erste Schritte“.

## Herstellen einer Verbindung zur richtigen Datenansicht oder Report Suite

Eine Datenansicht ist ein Container in Customer Journey Analytics, der bestimmt, wie Daten interpretiert werden. Eine Report Suite ist ein Container in Adobe Analytics, der die Daten enthält, die von Ihren Sites und Programmen erfasst werden.

Möglicherweise haben Sie Zugriff auf verschiedene Datenansichten in Customer Journey Analytics oder Report Suites in Adobe Analytics. Jeder Knoten kann verschiedene Dimensionen und Metriken enthalten, die Coworker bei der Datenanalyse verwenden kann.

### Festlegen, welche Datenansichten oder Report Suites Sie verwenden möchten

Teilen Sie Ihrem Mitarbeiter die Arten von Fragen mit, die Sie beantwortet haben möchten, und fragen Sie ihn, auf welche Datenansichten oder Report Suites Sie Zugriff haben, die diese Informationen bereitstellen. Sie können auch [Berichtsstandardwerte im Speicher speichern](#add-a-data-view-or-report-suite-preference-in-memory).

**Sie:**

>[!BEGINSHADEBOX]

Ich bin daran interessiert zu erfahren, wo Kunden auf der Kunden-Journey abbrechen. Auf welche Datenansichten in Customer Journey Analytics habe ich Zugriff, die diese Frage für mich beantworten können?

>[!ENDSHADEBOX]

**Chat-Antwort eines Kollegen:**

>[!BEGINSHADEBOX]

Sie haben Zugriff auf drei Datenansichten. Die Datenansicht `Customer lifecycle` enthält die folgenden Dimensionen und Metriken, die am besten für die Beantwortung Ihrer Frage geeignet sind.

>[!ENDSHADEBOX]

**Sie:**

>[!BEGINSHADEBOX]

Toll, verwenden wir diese Datenansicht.

>[!ENDSHADEBOX]

**Chat-Antwort eines Kollegen:**

>[!BEGINSHADEBOX]

Okay, ich verwende die Datenansicht `Customer lifecycle`, um zukünftige Fragen in dieser Chat-Sitzung zu beantworten.

>[!ENDSHADEBOX]

### Berichtsstandardwerte speichern {#add-a-data-view-or-report-suite-preference-in-memory}

Bitten Sie den Kollegen-Chat ausdrücklich, sich Ihre standardmäßige Datenansicht oder Report Suite zu merken. Bitten Sie ihn beispielsweise daran zu erinnern, dass Ihre Standarddatenansicht `Customer lifecycle` ist.

Sie können auch Voreinstellungen für Datensätze, Dimensionen und Filter anfordern. Ein Mitarbeiter bewertet, ob die angeforderten Voreinstellungen gültig sind.

Überprüfen Sie die Bestätigungskarte oder Benachrichtigung im Chat, wenn ein Kollege die Voreinstellung speichert. Der Kollege wendet den gespeicherten Standard an, wenn dies in späteren Konversationen relevant ist.

Eine gespeicherte Voreinstellung gewährt keinen Datenzugriff und definiert keine Metriken. Informationen zu unterstützten Voreinstellungen und Ausschlüssen finden Sie unter [Speicher in Coworker](/help/customizations/memory/what-is-memory.md).

## Beispiel: Finden Sie heraus, wo Kunden abbrechen

Sie können Coworker Chat bitten, Ihre Daten zu verwenden, um geschäftliche Fragen zu analysieren.

Als Marketing-Manager, Merchandiser oder Wachstumsleiter möchten Sie vielleicht verstehen, wo Kundinnen und Kunden den Weg zum Kauf verlassen, warum sie ihn getan haben und was getan werden kann, um höhere Konversionsraten zu erzielen.

>[!NOTE]
>
>Die folgenden Abbildungen zeigen beispielhafte Daten für eine fiktive retailer [!DNL TechPulse Electronics], die zur Darstellung der Konversationsform verwendet wird.

### Die Arten von Fragen, die Sie stellen können

Sie müssen nicht wissen, was eine „Fallout-Visualisierung“ ist oder welche Metrik in welchen Slot passt. Beschreiben Sie stattdessen das Ergebnis, das Ihnen wichtig ist, in einfacher Sprache:

* „Wo verlieren wir Menschen auf dem Weg zum Kauf?“
* „Was ist meine vollständige Konversion von funnel, von der Produktansicht bis zum Checkout?“
* „Welche Marketing-Kanäle lecken am meisten zwischen Warenkorb und Kauf?“
* „Ist der Warenkorbabbruch auf Mobilgeräten oder Desktop-Computern schlimmer?“
* „Konvertieren Menschen aus Paid Social anders als Menschen aus E-Mails?“

### Das Gespräch

#### &#x200B;1. Beginnen Sie mit der Geschäftsfrage

**Sie:**

>[!BEGINSHADEBOX]

Wo verlieren wir Menschen auf dem Weg zum Kauf?

>[!ENDSHADEBOX]

**Chat-Antwort eines Kollegen:**

Beachten Sie, dass im Coworker Chat die richtige Visualisierung ausgewählt wird, die Touchpoints sequenziert und sogar empfohlene nächste Schritte hinzufügt.

>[!BEGINSHADEBOX]

![Funnel-Tabelle mit den Sitzungszahlen, Konversionsraten und Abbrüchen bei jedem Schritt von der Sitzung bis zum Kauf](../../assets/coworker-funnel-response.png)

Dies ist eine funnel-Frage. Lassen Sie mich die funnel-Konversion ausführen, um zu sehen, wo es auf dem Kaufpfad zu einer Abnahme kommt.

Hier verliert man Menschen:

| Funnel-Schritt | Anzahl | Konvertierung in nächste | Abbruch |
| --- | --- | --- | --- |
| Sessions | 137,476 | 45,0 % Produkt ansehen | 55% verlassen, ohne Produkte zu durchsuchen |
| Produktansichten | 61,845 | 55,0 % In den Warenkorb | 45 % durchsuchen, aber nicht hinzufügen |
| Hinzufügungen zum Warenkorb | 34,045 | 16,4 % Kauf | 83,6 % Warenkorbabbruch |
| Käufe | 5,582 | — | — |

**Die große Erkenntnis: Der zu kaufende Warenkorb ist Ihr größtes Leck**

28.463 Personen fügen Artikel zu ihrem Warenkorb hinzu, schließen den Kauf jedoch nie ab. Dies entspricht einer Abgaberate von 83,6 % bei Warenkorb - dem bei weitem größten Einzelfehler.

**Was Sie daraus über Prioritäten lernen können:**

| Priorität | Problem | Opportunity-Umfang |
| --- | --- | --- |
| #1 | Warenkorbabbruch bei Kaufabbruch (Rückgang um 83,6 %) | 28.463 verlorene Käufer |
| #2 | Sitzung zur Produktansicht (55 % nie durchsuchen) | 75.631 Sitzungen ohne Produktinteraktion |
| #3 | Produktansicht zum Warenkorb (45 % fügen nicht hinzu) | 27.800 Interessierte, aber unverbindlich |

**Empfohlene nächste Schritte:**

1. Warenkorbabbruch nach Marketing-Kanal aufschlüsseln - Bringen bestimmte Kanäle Low-Intent-Traffic, der zum Warenkorb hinzukommt, aber nie kauft?
1. Betrachten Sie den Warenkorbabbruch nach Gerätetyp - Tötet die Reibung beim mobilen Checkout Konversionen?
1. Ermitteln Sie, welche Produkte am häufigsten aufgegeben werden - Preisproblem? Versand-Überraschung?

**Auf welche davon möchte ich als Nächstes eingehen?** Die Kanalaufschlüsselung würde Ihnen direkt mitteilen, welche Marketing-Aktionen Ihnen „fast-Käufer“ gegenüber tatsächlichen Käufern bringen.

>[!ENDSHADEBOX]

#### &#x200B;2. In das Leck bohren

**Sie:**

>[!BEGINSHADEBOX]

Okay, lassen Sie uns nach Marketing-Kanal aufschlüsseln

>[!ENDSHADEBOX]

**Chat-Antwort eines Kollegen:**

>[!BEGINSHADEBOX]

![Funnel-Tabelle mit den Konversionsraten und Abbrüchen aufgeschlüsselt nach Marketing-Kanal](../../assets/coworker-funnel-response2.png)

Es gibt eine benutzerdefinierte Dimension **Marketing-Kanal**. Lassen Sie mich den funnel daran entnehmen, dann die Konversionsraten pro Kanal berechnen und feststellen, wo jeder Kanal undicht ist.

**Das Urteil: Das Leck ist nicht kanalspezifisch**

Das ist eine wirklich aufschlussreiche Erkenntnis. Hier finden Sie die Aufschlüsselung nach funnel pro Kanal:

| Kanal | Sessions | Zur Produktansicht | Zum Warenkorb hinzufügen | Zu erwerben | Konversion insgesamt | Umsatz/Sitzung |
| --- | --- | --- | --- | --- | --- | --- |
| Paid Search | 43,958 | 45.1% | 54.6% | 16.6% | 4.09% | $499.58 |
| Organische Suche | 31,492 | 44.9% | 54.9% | 16.9% | 4.17% | $494.76 |
| Direkt | 25,245 | 43.6% | 55.4% | 15.8% | 3.82% | $497.29 |
| E-Mail | 17,586 | 45.3% | 55.4% | 16.2% | 4.07% | $501.13 |
| Bezahlte Social Media | 12,684 | 45.4% | 55.7% | 16.0% | 4.03% | $512.17 |
| Anzeige | 6,511 | 45.3% | 55.7% | 16.2% | 4.09% | $501.45 |

**Wichtige Erkenntnisse:**

1. Die Abladung vom Warenkorb zum Kauf ist über alle Kanäle hinweg einheitlich schlecht (83-84 %). Das heißt, es geht nicht um die Traffic-Qualität, sondern darum, dass jeder Kanal die Leute ähnlich schnell in den Warenkorb konvertiert. Das Leck liegt in Ihrem Checkout-Erlebnis selbst, nicht in Ihrem Marketing.
1. Kein Kanal ist bei der Konvertierung signifikant besser oder schlechter. Die Gesamtkonversionsraten liegen dicht zwischen 3,8 % und 4,2 %, und der Umsatz pro Sitzung ist nahezu identisch (495 - 512 $).
1. Wo die Auswirkungen auf das Volumen am wichtigsten sind: Die bezahlte Suche verliert die meisten Menschen in absoluten Zahlen (9.015 Warenkorbabbrüche), gefolgt von der organischen Suche (6.449 verloren). Dies sind die größten Chancen in Bezug auf den Wert eines Dollars, da sie den meisten Traffic verursachen.

**Was Ihnen das strategisch sagt**

Die Marketing-Kanäle machen ihren Job - sie alle bringen die Leute dazu sich zu interessieren und fügen zum Warenkorb zu ähnlichen Preisen hinzu. Das Problem liegt im Downstream des Marketings: Ihr Checkout und Zahlungsfluss ist dort, wo das Geld durchsickert.

**Empfohlene nächste Untersuchungen:**

1. Aufschlüsselung des Verlassens des Warenkorbs für Mobilgeräte nach Produktkategorie — Ist es bei teuren Artikeln (was auf Probleme mit dem Vertrauen in den mobilen Zahlungsverkehr hindeutet) schlechter?
1. Sehen Sie, welche Marketing-Kanäle den meisten mobilen Traffic verursachen - geben Sie dafür bezahlte Medienbudgets aus, um Leute in ein kaputtes mobiles funnel zu schicken?
1. Überprüfen Sie, ob ein Seiten- oder Site-Abschnittssignal vorliegt - können wir sehen, welche Checkout-Seiten mobile Benutzer zuletzt aufgerufen haben, bevor sie aufgeben?

**Welchen Blickwinkel möchten Sie als Nächstes untersuchen?**

>[!ENDSHADEBOX]

#### &#x200B;3. Weiter untersuchen

**Sie:**

>[!BEGINSHADEBOX]

Interessant. Versuchen wir, nach Gerätetyp aufzuschlüsseln.

>[!ENDSHADEBOX]

**Chat-Antwort eines Kollegen:**

>[!BEGINSHADEBOX]

![Funnel-Tabelle mit den Konversionsraten und Abbrüchen aufgeschlüsselt nach Gerätetyp](../../assets/coworker-funnel-response3.png)

**Gefunden: Der mobile Checkout ist fehlerhaft**

Der funnel ist geräteübergreifend bis zum Checkout identisch - dann fällt Mobile von einer Klippe:

| Gerät | Sessions | Zur Produktansicht | Zum Warenkorb hinzufügen | Zu erwerben | Konversion insgesamt |
| --- | --- | --- | --- | --- | --- |
| Desktop | 70,172 | 44.9% | 54.8% | 23.2% | 5.70% |
| Tablet | 13,855 | 44.7% | 55.6% | 14.3% | 3.56% |
| Mobile | 53,449 | 44.9% | 55.3% | 8.1% | 2.02% |

**Die Raucherpistole**

| Metrik | Desktop | Mobile | Lücke |
| --- | --- | --- | --- |
| Warenkorb zur Kaufrate | 23.2% | 8.1% | 15 Prozentpunkte |
| Mobile ist | – | 2,8fach schlechter | — |
| Transaktionsabbrüche | 13,274 | 12,178 | Nahezu das gleiche absolute Volumen |

Das Browsen und Hinzufügen zum Warenkorb funktioniert auf Mobilgeräten einwandfrei (identische Browser-Rate von ~45 %, ~55 % Quote von Hinzufügungen zum Warenkorb). Die Menschen sind gleichermaßen interessiert und engagiert. Aber irgendetwas im mobilen Checkout-Fluss bringt Konversionen zum Erliegen.

**Die Umsatzmöglichkeit**

Wenn die Mobile-Kasse mit derselben Rate wie die Desktop-PCs konvertiert würde, würden Sie ca. 1.991 zusätzliche Käufe erzielen - eine Steigerung des gesamten Kaufvolumens um 35 % durch die Behebung eines Erlebnisses.

**Was passiert wahrscheinlich**

Das Datenmuster (gleiches Engagement, katastrophaler Checkout-Rückgang) ist ein klassisches Signal für:

* Reibungsloser Ablauf von Zahlungsformularen auf kleinen Bildschirmen (Probleme beim automatischen Ausfüllen, Formular-Layout)
* Unerwartete Kosten an der Kasse (Versand, Steuer), die Aufkleber-Schock verursachen
* Gast-Checkout nicht verfügbar oder Anmeldewand auf Mobilgerät
* Seitenladeprobleme oder Zeitüberschreitungsprobleme bei der Zahlungsverarbeitung auf Mobilgeräten

**Empfohlene nächste Schritte:**

1. Aufschlüsselung des Verlassens des Warenkorbs für Mobilgeräte nach Produktkategorie — Ist es bei teuren Artikeln (was auf Probleme mit dem Vertrauen in den mobilen Zahlungsverkehr hindeutet) schlechter?
1. Sehen Sie, welche Marketing-Kanäle den meisten mobilen Traffic verursachen - geben Sie dafür bezahlte Medienbudgets aus, um Leute in ein kaputtes mobiles funnel zu schicken?
1. Überprüfen Sie, ob die Kampagne „holiday_flash_sale“ eine bessere Checkout-Konversion hatte - dringengesteuerte Kampagnen könnten die Checkout-Reibung überwinden.

**Welche möchten Sie untersuchen, oder reicht dieser Nachweis aus, um ihn zu Ihrem UX- und Checkout-Team zu bringen?**

>[!ENDSHADEBOX]

#### &#x200B;4. Aus ihr eine Entscheidung machen

**Sie:**

>[!BEGINSHADEBOX]

Was soll ich also tun?

>[!ENDSHADEBOX]

**Chat-Antwort eines Kollegen:**

>[!BEGINSHADEBOX]

Basierend auf dem, was die Daten zeigen, würde ich mich hier konzentrieren:

* **Mobile-Checkout beheben - es handelt sich nicht um ein Kanalproblem.** Jeder Kanal konvertiert Personen zu einem ähnlichen, gesunden Tempo in den Warenkorb, sodass die Anzeigenausgaben überall funktionieren. Der Umsatz geht insbesondere im Mobile-Checkout-Fluss verloren, in den die Fehlerbehebung gehört.
* **Beginnen Sie mit der Zahlung und Formularreibungszeit.** Dies sind die häufigsten Gründe dafür, dass vorsätzliche Mobilkäufer ihren Warenkorb verlassen. Mobile Wallet-Optionen anzubieten und das Formular zu kürzen sind in der Regel die schnellsten Gewinne.
* **Nach der Fehlerbehebung erneut überprüfen.** Sobald die Checkout-Änderungen versendet werden, sollten Sie überprüfen, ob sich die Warenkorb-Kaufrate von Mobile auf die Desktop-Rate von 23,2 % zubewegt.

Soll ich das als Projekt speichern, damit Sie es verfolgen können, oder einen Warnhinweis einrichten, wenn der Kauf von Mobilgeräten per Warenkorb unter einen Schwellenwert fällt?

>[!ENDSHADEBOX]

### Was geschah

Bei vier fremdsprachigen Fragen hat uns die Kollegin geholfen:

* Erstellen Sie eine mehrstufige Konversions-funnel und kennzeichnen Sie „Warenkorb-zu-Kauf“ als größtes Leck
* Marketing-Kanal als Ursache ausschließen - jeder Kanal sickerte fast mit der gleichen Rate durch
* Isolieren Sie das eigentliche Problem der mobilen Kasse und quantifizieren Sie die Fehlerbehebung bei einer Steigerung der Käufe um 35 %.
* Entscheiden Sie sich für eine Lösung, die Ihre Prioritäten setzt: mobiles Bezahlen und Formularkonflikte. Dies entspricht einer Konversionsrate von 23,2 % für Desktop-Computer

## Öffnen einer Visualisierung in Analysis Workspace

Nachdem ein Kollege eine Visualisierung erstellt hat, können Sie sie in Analysis Workspace öffnen, um eine tiefere Analyse und granulare Steuerung zu ermöglichen. Die Visualisierung wird in einem neuen Analysis Workspace-Projekt in Customer Journey Analytics oder Adobe Analytics geöffnet, je nach Datenquelle.

Öffnen einer Visualisierung in einem neuen Analysis Workspace-Projekt:

1. Wählen Sie neben einer in Coworker erstellten Visualisierung eine der folgenden Optionen aus:

   * [!UICONTROL **In CJA analysieren**] für eine Visualisierung, die auf einer Customer Journey Analytics-Datenansicht basiert
   * [!UICONTROL **In Analysis Workspace analysieren**] für eine Visualisierung, die auf einer Adobe Analytics Report Suite basiert

1. Wenn die Visualisierung in Analysis Workspace geöffnet ist, können Sie die Browser-Benutzeroberfläche per Drag-and-Drop verwenden, um Änderungen vorzunehmen, Ihre Analyse weiter zu erstellen und vieles mehr. In Customer Journey Analytics können Sie auch eine Zielgruppe erstellen.

1. (Optional) Geben Sie Ihr Workspace-Projekt für jeden frei.

   Weitere Informationen zu Analysis Workspace finden Sie unter [Übersicht über Analysis Workspace](https://experienceleague.adobe.com/de/docs/analytics-platform/using/cja-workspace/home) in der Customer Journey Analytics-Dokumentation oder [Übersicht über Analysis Workspace](https://experienceleague.adobe.com/en/docs/analytics/analyze/analysis-workspace/home) in der Adobe Analytics-Dokumentation.

## Nächste Schritte

Weitere Anwendungsfälle, die Fähigkeiten, die Coworker Chat zur Analyse Ihrer Daten verwendet, und Best Practices für das Schreiben von Eingabeaufforderungen finden Sie unter [Daten mit Coworker Chat analysieren](/help/chat/use-cases/data-insights/analytics-overview.md).
