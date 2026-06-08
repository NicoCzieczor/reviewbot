Aufgabe 1.1


4: 

   |*"Explain the overall architecture of PyCQA/flake8. What are its main components?"*|Application-Orchestrator Plugin-System via entry_points, Check-Runner für physical/logical/AST/token, pycodestyle + pyflakes als Built-ins|korrekt|

   |*"How does flake8 detect unused imports? Walk me through the code path."*|pyflakes als AST-Plugin, traversiert Symbol-Tabelle, trackt Bindings vs. Usages, unreferenzierte Imports → F401|Unvollständig, nennt z.B. keine konkreten Klassen|

   |*"What is the difference between flake8 plugins and flake8 extensions? Give a concrete example."*|Plugin = Paket das via entry_points registriert, Extension = Hook-Typ den es implementiert. Beispiel: flake8-bugbear|korrekt|

   |*"Explain the overall architecture of PyCQA/bandit. How does it differ from flake8 architecturally?"*|Security-Scanner vs. Linter, context-Objekt mit Security-Metadaten, Severity/Confidence statt Error-Codes|korrekt|

   |*"What are the limitations of bandit compared to a full SAST tool like SonarQube?"*|Kein inter-file Dataflow, kein Taint-Tracking, keine Enterprise-Features (Dashboards, CI-Integration), nur Python|korrekt|


5:

Inline suggestion: def review():
    print("This is a review function.")

Chat: Checked die file, merkt sie ist leer und fragt nach was er machen soll etc.

Die inline suggestion würde ich immer dann verwenden wenn ich schon weiß was ich schreiben werden. Sie macht das lange schreiben kürzer, gerade bei so standard Zeilen. Den Chat verwendet man wenn man vielleicht direkt etwas mehr möchte ODER nicht direkt weiß man schreiben wird aber eine Idee hat.



a) Ziel ist es "Reviewbot" zu entwickeln, ein KI-gestütztes Code-Review-System.
-Es soll den Code automatisch auf Sicherheitslücken, Qualitätsprobleme und fehlende Dokumentation prüft.
-Als CLI Tool einfach bedienbar sein
-Später als Agent selbst Kontext sammeln können bevor er reviewt

b)  
-Plugin-System über Entry Points - flake8
-AST-basierte Analyse - flake8/bandit
-Severity and Confidence pro Finding - bandit
-Delegieren an spezialisierte Tools - flake8
-Unterdrückung von False Positives - bandit

