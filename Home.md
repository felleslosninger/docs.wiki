Denne wiki inneholder dokumentasjon av GitHub Pages løsninger som benyttes for Difi's fellesløsninger, og  sidene er bygget opp ved å bruke GitHub Pages, og Jekyll som statisk side-generator, og følgende er en grafisk fremstilling av hvordan dette er bygd opp:

![Oversikt](https://github.com/difi/felleslosninger/blob/gh-pages/overview.png)


Strukturen på siden er bygget opp slik
<div class="language-sh highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="nb"></span>
├── _config.yml - konfigurasjonsinformasjon for siden
├── _data
|   └── inneholder ulike metadata filer i yaml format, eksempelvis de ulike tekstene som benyttes i sidemenyen
├── _docs
|   └── Denne mappen inneholder undermapper for de ulike produktene, og under der ligger de tilhørende markdown filene
├── _includes
|   └── Denne mappen inneholder filer som inkluderes i layout dokumentene.
├── _layouts
|   └── Her finnes de ulike layout filene i html-format
├── _sass
|   └── Ulike stylesheet filer som .scss finnes i denne mappen
├── _site
|   └── Innhold i denne mappen re-genereres for hver gang siden bygges, og er det som faktisk publiseres.
├── assets
|   └── Her finnes stylesheet (css) og ulike javascript som benyttes på siden.
├── images
|   └── Ulike bildefiler som benyttes i dokumentasjonen
├── feed.xml - rss xml filen
└── index.md - Innholdsfil for hovedsiden eller landingssiden.
</code></pre></div></div>

I tillegg finnes det en readme fil, som er den teksten som ligger på hovedsiden i selve GitHub repoet, denne publiseres ikke. Det ligger også noen lisens filer og code of conduct som ikke publiseres, men som følger med themet som er benyttet.

Ytterligere informasjon og detaljer vedr GitHub Pages og Jekyll finnes her:
* https://help.github.com/en/articles/about-github-pages-and-jekyll
* https://jekyllrb.com/