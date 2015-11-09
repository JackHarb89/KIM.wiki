# Project: K.I.M
# Date: 9.11.2015 - 10:30
## Agenda:
* Kanban - White Box Assets
* Dialoge - Message
* Backlog - Ghettoblaster

## Participants
1. Steven
1. Michael
1. Marcel

## Topics & Actions
## Kanban - White Box Assets: 
###Welche Assets werden in der White Box benötigt damit das erste Puzzle funktioniert?

* Ghettoblaster mit Batteriefach
* Spint mit Tür
* Door-Control mit Klappe
* Door-Control Schrauben
* Batterie
* Schraubenzieher
* Tablet

### Wo werden fertige Assets für andere Mitglieder hingelegt?

Fertige Assets werden in der Unreal Engine Importiert und auf Github gepusht.

### Wird eine Start-Animation oder dergleichen benötigt?

Ja, die Start-Animation beinhaltet das Erwachen des Spielers bis er aufsteht.
Wenn dies aber nicht bis Gate 1 zu schaffen ist startet der Spieler stehend in der Kajüte.

### Werden Dialoge benötigt?

Ja, folgende Dialoge werden für das Puzzle benötigt:

<Table Border=0>
<TR>
<TH>Character</TH>
<TH>Part des Puzzles</TH>
<TH>vermittelte Message</TH>
</TR>
<TR>
<TH>K.I.M</TH>
<TD>Start</TD>
<TD>Die Stromgeneratoren sind Ausgefallen, Notstrom Aktiv, beschränkte Nutzung der Systeme</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Start</TD>
<TD>Ich muss den Strom wieder aktivieren</TD>
</TR>
<TR>
<TH>Thomas u. K.I.M</TH>
<TD>am Door-Control</TD>
<TD>Thomas: Die Tür geht nicht auf. Wie soll ich den Strom aktivieren wenn ich nicht raus kann? <br> K.I.M: Du kannst mit einer Energiequelle die Türsteuerung überbrücken. <br> Thomas: Woher soll ich jetzt eine Energiequelle nehmen???</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Versuch Door-Control zu öffnen</TD>
<TD>Ohne Werkzeug bekomme ich die Steuerung nicht auf!</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Findet Schraubenzieher</TD>
<TD>Wie nützlich</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Bearbeitet Door-Control</TD>
<TD>Ich bin ein guter Handwerker</TD>
</TR>
<TH>Thomas</TH>
<TD>Door-Control offen</TD>
<TD>Ach ja...die Energiequelle</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>am Spint von Thomas</TD>
<TD>Wieso muss mein Spint immer Klemmen? Hätte ich nur was Spitzes zum öffnen bei mir.</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Kimberly's Spint</TD>
<TD>Der Spint meiner Frau, sehen wir doch mal was Sie alles hat.</TD>
</TR>
<TR>
<TH>Kimberly (Videolog)</TH>
<TD>Thomas hat Kimberlys Tablet aufgenommen</TD>
<TD>Hi Schatz!<br> Was machst du an meinem Spint??? <br> Lass die Finger von meinen Sachen!!! </TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Nach Videolog</TD>
<TD>Ich soll lieber nicht mehr hier herumwühlen. Aber...</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>nach dem Öffen von Thomas Spints</TD>
<TD>Ich mach das Ding nie wieder zu...</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Thomas sieht Ghettoblaster</TD>
<TD>Na sieh mal was wir da haben.</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Erhalt der Batterie</TD>
<TD>Eine Batterie! Hoffentich ist sie nicht leer!</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Thomas hängt Battier an Door-Control</TD>
<TD>Bitte lass es funktionieren! Bitte lass es funktionieren!</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Die Tür geht auf</TD>
<TD>Freiheit!</TD>
</TR>
<TR>
<TH>Thomas</TH>
<TD>Random</TD>
<TD>Was würde Kimberly machen..(etc.)</TD>
</TR>
</TABLE>

## Backlog 
### Wie der Spieler von rotierenden Objekten wie zB dem Ghettoblaster das zweite Objekt und wie wird das gehandhabt?

Das zweite Objekt zum Einsammeln (Bsp.: Batterie) werden ohne Interaktion rausgefadet und bei Nutzung eingefadet. UI-Symbol als Feedback. 

### Wo soll der Pivet von rotierenden Objekten angelegt sein?

Bei allen Objekten, mit die der Spieler aufheben oder rotieren kann liegt der Pivel in der Mitte des Objekts.

### Sollen Assets, die man aufheben kann, in der Kanban-Liste gekennzeichnet werden?

Es ist von Vorteil das man die Assets kennzeichnet. Objekte die man aufheben kann sollen mit "Pick up" gekennzeichnet werden. Objekte die Rotieren mit "Rotate".




