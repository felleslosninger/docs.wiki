For å legge til en rss/xml feed på siden, så må noen variabler finnes i `_config.yml` (name,description och url). Disse verdiene blir brukt som "site info" i feeden.

Selve feed.xml filen ligger på rot, og den er mulig å sette opp på ulike måter med for eksempel en kategori feed. Denne siten benytter et mer fundamentalt nivå, og den genererer en liste av de siste 10 postene/dokumentene på siden.

Om man ønsker å øke eller minske antallet poster i output av feeden så kan man editere følgende linje:

```liquid
{ for post in site.posts limit:10 }
``` 
Ved å endre verdien limit:10 til det man måtte ønske.

Det er også lagt inn en lenke til feed.xml i footer-seksjonen av siden, slik at brukerne enkelt kan finne den.