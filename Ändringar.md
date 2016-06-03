04 - 29 - 16  

Tog bort beskrivning av schema eftersom vem behöver beskriva det?, inte ens scenarion täcker den funktionen. Bestämde också att ta bort notifikationknappen i "Overview" tills vidare.  

05 - 03 - 16  

Tog bort preview av schema för jag tror inte att den är nödvändigt och vet inte heller hur jag ska få det fungera.  

05 -17 - 16  

Överväger att ta bort notifikationsfunktionen, tog bort den

06-03
Alla ändringar(som jag kommer ihåg är) som jag inte har nämnt tidigare är:
Tog bort notifikation propertyn från class User och tog bort att man kan ställa in det när man registrerar. Har också fixat seed.rb att exkludera det. Måste reseeda innan användning.
La till en logo på framsida, det fanns en massa plats att använda och jag behövde en photoshoppad bild för betyg.
Jag la "Parents/Add"-knappen tillsammans med "Create Event", "Schedule" efter kritik från min syster
"Events" kommer inte in som rade av text, utan i seperata divs som radar sig efter varandra och lägger sig på en nytt rad efter att ha nått andra sidan av sidan
"Overview" av föräldrarkonto är ändrad till ungefär samma som en vanlig konto men kan inte se "Events" med secret propertyn 'Yes' och kan i "User Schedule" se vilka "lesson" tillhör vilken user
Kalender har samma design, men man kan tyvärr inte byta månad. Skapade en Expand/Collapse knapp för att stoppa överflöde av Events ifall man har många
Tog bort emailfältet av add_user då den var inte nödvändigt
Gjorde så att det finns en div där man skapar sin schema först innan man skapar lessons. Detta sker på samma sida, "Create/Edit Schedule"  

Ifall jag har glömt något, kolla beskrivningen på commits eller fråga mig

