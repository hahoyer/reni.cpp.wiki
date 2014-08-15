reni.cpp ist eine experimentelle Implementation einer Programmiersprache namens "Reni".
Zum Implementieren wird C++ benutzt. Die Entwicklungsumgebung ist Microsoft Visual Studio mit Resharper C++. 
"Reni" ist eine in Entwicklung begriffene Programmierspache. "Reni" ist streng getypt, funktional, stark generisch, maschinennah (nicht maschinenabhängig!) aber auch high-level. 

# "Hello world" 
Die einfachsten Elemente von "Reni" sind ganze Zahlen. Da gibt es nicht viel zu sagen: Folgen von Ziffern 0-9, eventuell mit einem vorangestellten Minuszeichen (-).   
Ein bisschen komplexere Elemente sind Zeichenketten. Das sind irgendwelche Zeichen, die von einfachen (') oder doppelten (") Anführungsstrichen begrenzt sind.  
Folgendes ist dabei zu beachten:    
1. Die Anführungsstriche am Anfang und am Ende müssen gleich sein. Beispiele: "asdf" oder 'qwer'    
2. Wenn die Zeichen der Zeichenkette das Anführungsstrichzeichen enthalten müssen, so muss es verdoppelt werden.   
   Beispiele: "Sag ""Tschüss"", Dieter" oder 'L''Oreal' aber "L'Oreal" oder 'Sag "Tschüss", Dieter'  
3. Eine Zeichenkette kann nicht über mehr als eine Zeile gehen.   

Es gibt einige vordefinierte Namen für Sachen. Eins davon ist "dump_print". Damit wird etwas in die Console, ein Logfile oder das Debug-Output-Fenster ausgegeben.   
Beispiel:  
`1 dump_print`    
Dieses erste kleine Programm wird eine 1 in die Console oder so schreiben.       
2. Beispiel:  
`"Hallo world" dump_print`  
Das ist das allseits berühmte Hallo-World-Programm in "Reni".  

