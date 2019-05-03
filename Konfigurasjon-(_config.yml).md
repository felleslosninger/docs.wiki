Konfigurasjon av dokumentasjonssiden som helhet, gjøres i filen `_config.yml`.

Denne filen benytter YAML som syntaks og inneholder metadata og konfigurasjonsvariabler som gjelder for hele siden, blant annet sidens tittel, url, default verdier for innholdsfiler osv. Filen innholder også kommentarer som forteller hva de ulike variablene gjør, eller benyttes til.

For å aksessere disse variablene benyttes et språk som kalles [Liquid](https://shopify.github.io/liquid/), og variablene hentes ved å skrive `site.variabel`

Eksempel:
```Liquid
{% if site.glossary == true %}
<li>{% include glossary.html %}</li>
{% endif %}
```
 Denne vil se etter variabelen glossary i `_config.yml`filen:

```yaml
 # inserts glossary link in top nav bar
 glossary: true
 ```

 Settes denne variabelen til false, vil ikke ordliste ikonet i toppnavigasjonen vises.