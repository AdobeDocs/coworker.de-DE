---
title: DataBricks Genie One externer Connector
description: Erfahren Sie, wie Sie den externen Connector Genie One von Databricks in CX Enterprise Coworker mit OAuth-Pro-Person-Anmeldung und den erforderlichen Bereichen für den Datenzugriff konfigurieren.
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="Dieser Connector befindet sich in der Beta-Phase."
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 2%
---

# Databricks Genie One externer Connector {#databricks-genie}

Verwenden Sie den externen Connector für [!DNL Databricks Genie One], um Fragen zu Ihren [!DNL Databricks]-Daten in Adobe CX Enterprise Coworker in einfacher Sprache zu stellen. [!DNL Genie One] schreibt die SQL und gibt die Antworten im Chat zurück. Der Connector verknüpft Coworker mit dem [!DNL Genie One] MCP-Server (Model Context Protocol) in Ihrem [!DNL Databricks]-Arbeitsbereich.

>[!AVAILABILITY]
>
>Der externe Connector [!DNL Databricks Genie One] befindet sich in der Beta-Phase. Die Dokumentation und die Funktionalität können sich ändern.

## Connector-Konfiguration {#connector-configuration}

Der Connector-Konfigurationsprozess besteht aus zwei separaten Teilen:

* **Organisations-Setup:** Ein Administrator verbindet einen Kollegen mit einem [!DNL Databricks]-Arbeitsbereich und konfiguriert die OAuth-App-Verbindung.
* **Mitgliederzugriff:** Jedes Mitglied meldet sich mit seiner eigenen [!DNL Databricks] Identität an. Der Zugriff erfolgt gemäß den Berechtigungen dieser Person.

Jede Person meldet sich mit ihrem eigenen Konto an. Der Connector verwendet die OAuth-Autorisierung von Benutzer zu Computer (U2M). Die Anmeldung beim Hauptbenutzer des Organisationsdienstes wird nicht unterstützt.

Mitarbeiter erteilt keine zusätzlichen [!DNL Databricks]-Berechtigungen. [!DNL Databricks] erzwingt [!DNL Unity Catalog] Berechtigungen für jede Anfrage mithilfe der Identität der angemeldeten Person.

## Voraussetzungen {#prerequisites}

Dieser Connector funktioniert mit [!DNL Databricks Genie One]. Legacy-MCP-URLs für [!DNL Genie] Speicherplatz werden nicht unterstützt. Um einen anderen [!DNL Databricks] MCP-Server zu verbinden, z. B. einen [!DNL Databricks SQL]-Server, fügen Sie ihn separat als Integration hinzu.

Bevor Sie beginnen, stellen Sie Folgendes sicher:

* **Für die Einrichtung einer Organisation:** Ein Konto mit der Berechtigung zum Verwalten von Organisations-Connectoren in einem Kollegen.
* **Für den Arbeitsbereich [!DNL Databricks]:** Der Host-Name eines Arbeitsbereichs, in dem [!DNL Genie One] verfügbar ist. Sie benötigen auch die Workspace-ID, wenn Sie eine Verbindung über eine benutzerdefinierte oder veraltete regionale URL herstellen.
* **Für die Anmeldung pro Person:** Eine [!DNL Databricks] OAuth-App-Verbindung und deren Client-ID. Außerdem benötigen Sie einen [!DNL Databricks]-Administrator, der die Umleitungs-URL des Kollegen registrieren kann.
* **Für OAuth-Bereiche:** Der `ai-gateway`-Bereich für den Zugriff auf [!DNL Genie One] und `offline_access` für Aktualisierungs-Token.
* **Für [!DNL Databricks]-Zugriff:** Workspace, [!DNL Genie] und Datenberechtigungen für jedes Mitglied. Diese Berechtigungen werden von der Arbeitskraft nicht gewährt.

>[!IMPORTANT]
>
>Geben Sie in Screenshots, Chats oder Support-Tickets niemals Client-Geheimnisse, Zugriffs-Token oder andere Anmeldeinformationen frei.

Anweisungen finden Sie in der folgenden [!DNL Databricks]-Dokumentation:

* [Genie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [Partner-OAuth-Anwendungen aktivieren oder deaktivieren](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [Autorisieren des Benutzerzugriffs auf Datenblöcke mit OAuth](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## Konfigurieren des Connectors für Ihre Organisation {#configure-organization}

Administratoren stellen den [!DNL Databricks Genie One]-Connector für alle Personen in der Organisation zur Verfügung. Änderungen auf der Seite „Organisation“ gelten für alle Benutzer in Ihrer Organisation. Nur ein Organisations-Admin kann diese Verbindung hinzufügen. Mitglieder können sie nicht über die Ansicht **[!UICONTROL Benutzer]** konfigurieren.

1. Öffnen Sie **[!UICONTROL Anpassungen]**, wählen Sie **[!UICONTROL Organisation]** und dann **[!UICONTROL Externe Connectoren]** aus. Wählen Sie auf der Karte **[!UICONTROL Databricks Genie One]** **[!UICONTROL Konfigurieren]**.

1. Im Dialogfeld **[!UICONTROL Datenblöcke konfigurieren Genie One]** schließen Sie die **[!UICONTROL Verbindungseinstellungen]** ab:

   | Einstellung | Beschreibung |
   | --- | --- |
   | **[!UICONTROL Workspace-Hostname]** | Erforderlich. Ihr Workspace-Host-Name, z. B. `<workspace>.cloud.databricks.com`, `<workspace>.gcp.databricks.com` oder `<workspace>.azuredatabricks.net`. |
   | **[!UICONTROL Workspace-ID]** | Optional für URLs pro Arbeitsbereich. Erforderlich, wenn eine Verbindung über eine benutzerdefinierte oder veraltete regionale URL von [!DNL Databricks] hergestellt wird. |

   Der Kollege füllt **[!UICONTROL Server-URL]** automatisch aus den Workspace-Einstellungen aus. Geben Sie keine MCP-URL für das alte [!DNL Genie] Leerzeichen ein.

1. Geben Sie unter **[!UICONTROL Authentifizierung]** die Anmeldeinformationen für Ihr OAuth-Programm für den Arbeitsbereich ein. Jedes Mitglied autorisiert die App mit seiner eigenen [!DNL Databricks] Identität.

   | Einstellung | Beschreibung |
   | --- | --- |
   | **[!UICONTROL Client-ID]** | Erforderlich. Die Client-ID, die [!DNL Databricks] nach dem Erstellen der App-Verbindung anzeigt. Ein Mitarbeiter verwendet diese Option, um jede Person zur Anmeldeseite von [!DNL Databricks] zu senden. |
   | **[!UICONTROL Client-Geheimnis]** | Optional. Geben Sie die geheimen Daten nur ein, wenn Sie die App-Verbindung als vertraulichen Client erstellt haben. Ohne Client-Geheimnis verwendet die App eine öffentliche Client-Konfiguration. |

   Der Connector fordert den `ai-gateway`-Bereich für den Zugriff auf [!DNL Genie One] und `offline_access` für Aktualisierungs-Token an. Ein Token mit dem Bereich `genie` gibt HTTP 403 von [!DNL Genie One] zurück. Verwenden Sie `genie` nicht anstelle von `ai-gateway`.

   Registrierungsanweisungen finden Sie unter **[!UICONTROL Einrichten der Workspace-OAuth-App]**. Befolgen Sie den Genehmigungsprozess Ihres Unternehmens für die OAuth-App und den von ihr angeforderten Zugriff.

   ![Konfigurieren Sie ein Dialogfeld von Databricks Genie One mit einer automatisch generierten Server-URL, Feldern für den Workspace-Hostnamen und die Workspace-ID, OAuth-Client-Anmeldeinformationen pro Person, MCP-Protokoll und einer Lesezeitüberschreitung von 300 Sekunden.](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. Überprüfen Sie die **[!UICONTROL Verbindungsdetails]**, und wählen Sie dann **[!UICONTROL Verbindung speichern]**. Das Protokoll ist MCP und das Lese-Timeout beträgt 300 Sekunden.

1. Öffnen Sie die gespeicherte Verbindungskonfiguration, um sich anzumelden und die Tools zu testen.

Der Connector bietet die folgenden Tools:

| Tool | Beschreibung |
| --- | --- |
| `genie_ask` | Frage [!DNL Genie]. |
| `genie_poll_response` | Überprüfen Sie den Status einer Antwort, die noch in Bearbeitung ist. |
| `genie_get_query_result` | Abrufen von Abfrageergebnissen. |
| `genie_cancel_response` | Bricht eine Antwort ab. |

Ein erfolgreicher Test bestätigt nicht, dass jedes Mitglied über die erforderlichen [!DNL Databricks] Berechtigungen verfügt.

## Verwenden des Connectors als Mitglied {#use-as-member}

Nachdem ein Administrator den Connector konfiguriert hat, öffnen Sie ihn über Ihre eigene **[!UICONTROL Ansicht „Anpassungen]**&quot;. Mitglieder können die Verbindung anzeigen und testen, sie jedoch nicht ändern oder entfernen.

1. Öffnen Sie **[!UICONTROL Anpassungen]**, wählen Sie **[!UICONTROL Benutzer]** und dann **[!UICONTROL Externe Connectoren]** aus.

1. Finde die **[!UICONTROL Databricks Genie One]**-Karte. Wenn Ihr Unternehmen den Connector nicht konfiguriert hat, zeigt die Karte **[!UICONTROL Nicht konfiguriert]** und **[!UICONTROL Noch nicht verfügbar an. Ihr Administrator muss dies einrichten.]** Es gibt keine Schaltfläche **[!UICONTROL Konfigurieren]** für Mitglieder. Bitten Sie Ihren Administrator also, [den Connector zu konfigurieren](#configure-organization).

1. Wenn auf der Karte **[!UICONTROL Anmelden erforderlich]** angezeigt wird, öffnen Sie den Connector, starten Sie die Anmeldung und melden Sie sich mit dem vorgesehenen Konto bei [!DNL Databricks] an. Führen Sie alle erforderlichen Schritte für Single Sign-on (SSO) oder Multi-Faktor-Authentifizierung (MFA) aus.

1. Nachdem Sie zu Ihrem Kollegen zurückgekehrt sind, vergewissern Sie sich, dass der Connector **[!UICONTROL Verbunden]** anzeigt. Überprüfen Sie die Tools, die Ihr Administrator aktiviert hat, und wählen Sie bei Bedarf **[!UICONTROL Verbindung testen]** aus.

   Ein erfolgreicher Test zeigt die erfolgreiche **[!UICONTROL Verbindung]** und die Anzahl der verfügbaren Tools an.

Die Memberansicht ist schreibgeschützt. Darin werden der Verbindungsstatus und die Tools angezeigt, die Ihr Administrator aktiviert hat. Sie geben weder das OAuth-Client-Geheimnis der Organisation ein noch ändern Sie die Tool-Auswahl. Wenn die Verbindung fehlschlägt, werden in den Connector-Details ein Fehler und technische Details angezeigt. Kopieren Sie die technischen Details und teilen Sie sie mit Ihrem Administrator.

Ein „Verbunden“-Status garantiert keinen Zugriff auf bestimmte Daten. Für [!DNL Databricks] Workspace, [!DNL Genie] und Daten gelten weiterhin Berechtigungen.

## Fehlerbehebung beim Zugriff {#troubleshoot-access}

Wenn die Einrichtung, Anmeldung oder der Zugriff fehlschlägt, wenden Sie sich an Ihren Administrator, um Folgendes zu überprüfen:

| Problem | Was zu überprüfen ist |
| --- | --- |
| Die Server-URL wird nicht aufgelöst | Geben Sie den richtigen Host-Namen für den Arbeitsbereich ein. Schließen Sie die Workspace-ID ein, wenn Sie eine benutzerdefinierte oder veraltete regionale URL verwenden. Coworker generiert die Server-URL aus diesen Einstellungen. |
| Die OAuth-Anmeldung schlägt fehl oder die Umleitungs-URL stimmt nicht überein | Für die OAuth-App-Verbindung [!DNL Databricks] ist die Umleitungs-URL für die beabsichtigte Co-Worker-Umgebung registriert. Die Client-ID und, falls verwendet, das Client-Geheimnis sind korrekt. |
| [!DNL Genie One] gibt HTTP 403 zurück | Das OAuth-Token hat den Bereich `ai-gateway`, nicht den Bereich `genie`. Der Connector fordert `offline_access` auch Aktualisierungs-Token an. |
| Anmeldung erfolgreich, aber [!DNL Genie] Anfragen schlagen fehl | Das angemeldete Mitglied verfügt über den erforderlichen Arbeitsbereich, [!DNL Genie] und Datenberechtigungen. Ihr Administrator kann die technischen Details und die aktivierten Tools überprüfen. |
| Ein Mitglied kann den Connector nicht sehen oder konfigurieren | Ein Administrator muss [!DNL Databricks Genie One] zuerst in der Ansicht **[!UICONTROL Organisation]** konfigurieren. Mitglieder können diese Verbindung nicht erstellen. |
