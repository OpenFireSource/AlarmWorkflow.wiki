# Entwicklungsumgebung
Folgendes wird benötigt um AlarmWorkflow zu entwickeln:

* Windows XP/Vista/7/8
* [Microsoft .NET Framework 4.0](http://www.microsoft.com/de-de/download/details.aspx?id=17718)
* [Microsoft Visual Studio 2010 C# Express](http://go.microsoft.com/?linkid=9782374)

Für **Git** benötigt Ihr folgendes:
* [msysgit (Windows)](http://code.google.com/p/msysgit/)

Als komfortablen Git-Client auf Windows entweder:
* [GitHub for Windows (empfohlen, sehr komfortabel)](http://windows.github.com/)
Oder
* [TortoiseGit](http://code.google.com/p/tortoisegit/)

# Kompilieren
## Mit Buildskript
1. Im Hauptverzeichnis befindet sich eine "_BuildAll.bat_". Diese baut alles.
2. Zur PATH-Variable folgendes hinzufügen:
* x64: "C:\Windows\Microsoft.NET\Framework64\v4.0.30319"
* x86: "C:\Windows\Microsoft.NET\Framework\v4.0.30319"

## Manuell
Alternativ die Solutions in folgender Reihenfolge bauen:

1. Shared/AlarmWorkflow.Shared.sln
2. Shared/AlarmWorkflow.Shared.Jobs.sln
3. Shared/AlarmWorkflow.Shared.Parser.sln
4. Windows/AlarmWorkflow.Windows.sln