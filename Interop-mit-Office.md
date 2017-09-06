# Ausgangslage
Nachfolgend werden einige Erkenntnisse zu Interop mit Office festgehalten. Die Assemblies sind in `C:\Program Files (x86)\Microsoft Visual Studio 12.0\Visual Studio Tools for Office\PIA` zu finden. Die gewünschte Assembly (z.B. `Microsoft.Office.Interop.Outlook.dll`) muss in den Lib-Ordner kopiert und aus dem Projekt referenziert werden.

Damit der Aufruf funktioniert, muss die aufrufende Applikation unter dem gleichen Userkontext ausgeführt werden, wie die aufzurufende Applikation.

# Erstellen von Terminen im Outlook
Um im Outlook Termine zu erstellen, wird die Assembly `Microsoft.Office.Interop.Outlook.dll` verwendet. Für dieses Beispiel wurde die Version 11.0.5530.0 verwendet. Folgende Outlook-Versionen wurden erfolgreich getestet:

Version | Windows Version | Hinweise
--- | --- | ---
Outlook 2013 | Windows 8.1 | Funktioniert auch, wenn Outlook nicht gestartet ist.
Outlook 2010 | Windows 7 |  Funktioniert auch, wenn Outlook nicht gestartet ist.

Codebeispiel:
```csharp
Application outlookApplication = new Application();
AppointmentItem appointmentItem = (AppointmentItem)outlookApplication.CreateItem(OlItemType.olAppointmentItem);
 
appointmentItem.Subject = "Betreff";
appointmentItem.Location = "Ort";
appointmentItem.Body = "Termintext";
appointmentItem.Start = new DateTime();
appointmentItem.End = new DateTime();
appointmentItem.ReminderSet = false;
appointmentItem.BusyStatus = OlBusyStatus.olOutOfOffice;
appointmentItem.Save();
```