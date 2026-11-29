# Points à vérifier — Site LG Advisory

Ce fichier liste les points en attente de vérification ou de décision par le client (Laurent Gayet).
Il n'est pas publié (`.assetsignore`). Les mêmes points figurent dans le champ `verify` de chaque
source d'article (`articles/_sources/`). Quand un point est réglé, corriger la source, relancer
`node articles/_outils/construire.mjs`, puis cocher la ligne ou la supprimer.

Dernière mise à jour : 10/11/2026.

---

## 1. Décisions à prendre par le client

- [ ] **« Paquet fiscal : un Noël au mois d'août » (Les Nouvelles Fiscales, 2007)** : article masqué.
      Il est signé par Cécile Bellivier et Carmelina Gomez, pas par Laurent Gayet. Faut-il le retirer,
      ou le présenter comme rédigé sous sa direction ?
      → `2007-nouvelles-fiscales-paquet-fiscal-noel-aout.html`
- [ ] **« L'assurance vie luxembourgeoise confirme sa solidité » (Gestion de Fortune n° 327, sept. 2021)** :
      article masqué. Il est signé par la journaliste Pascale Besses-Boumard et cite Laurent Gayet.
      Faut-il le publier comme entretien ? Si oui, le texte reste à retranscrire.
      → `2021-gestion-de-fortune-luxembourg-solidite.html`
- [ ] **Crédit Suisse** : l'intro de l'accueil dit maintenant « Directeur juridique et fiscal dans une
      banque d'assurance ». En revanche, le Parcours (`index.html`, « Crédit Suisse en France ») et la
      frise (« Crédit Suisse (France) ») nomment toujours Crédit Suisse. Faut-il harmoniser ?

## 2. Pages ou scans manquants

- [ ] **« Les nouveaux paradigmes de la gestion de patrimoine » (Actes pratiques n° 3, juillet 2021)** :
      le scan est une impression Lexis 360 dont seules les pages 1, 3, 5 et 7 sur 7 ont été fournies.
      Il manque les pages 2, 4 et 6, ainsi que les appels des notes 2, 3 et 7. La pagination dans la
      revue est aussi à préciser.
      → `2021-actes-pratiques-nouveaux-paradigmes.html`
- [ ] **« Stock-options : l'Arlésienne internationale… » (Les Nouvelles Fiscales n° 986, 2007)** :
      seules les pages 22 et 23 sont scannées ; la suite manque.
      → `2007-nouvelles-fiscales-stock-options.html`
- [ ] **« Une réforme rampante pour les infortunés de l'ISF » (Les Nouvelles Fiscales, 2006)** : seule la première page est
      scannée ; la suite (« commentaire florilège ») manque.
      → `2006-nouvelles-fiscales-reforme-rampante-isf.html`
- [ ] **« L'assurance-vie, nouveau viatique de l'économie réelle… » (2020)** : seule la première page de la reprise est scannée.
      La revue de la reprise est aussi à préciser (l'original est paru dans Actes pratiques n° 1, janvier 2020).
      → `2020-actes-pratiques-assurance-vie-viatique.html`
- [ ] **« Comment les assureurs surmontent l'étau de la remontée des taux ? » (2023)** : le bas de la
      première colonne est coupé au scan. Une ligne peut manquer entre « la capacité à disposer » et
      « aujourd'hui » (marquée « […] » dans le texte).
      → `2023-assureurs-remontee-des-taux.html`

## 3. Références à identifier ou compléter

| Article | Ce qui manque | Source |
|---|---|---|
| Comment les assureurs surmontent… (2023) | **Revue inconnue** (affichée « Revue à préciser »), numéro, date, page. Texte proche de l'entretien Décideurs en ligne du 16/05/2023. | `2023-assureurs-remontee-des-taux.html` |
| La fiscalité française connaît une crise de la progressivité de l'impôt (entretien) | Titre exact de la revue (probablement Décideurs Stratégie Finance Droit), numéro, pages. **Année 2009 déduite du texte.** | `2009-decideurs-progressivite-impot.html` |
| Et si Darwin revenait… (Décideurs, 2021) | Mois de parution du guide « Décideurs – Gestion de patrimoine 2021 », numéro. | `2021-decideurs-darwin.html` |
| Luxembourg : le Mozart des contrats… | Revue, numéro, date (2015 ou plus tard). | `2016-luxembourg-mozart-des-contrats.html` |
| Le nouvel enjeu du consentement à l'impôt (2017) | Revue, numéro, pages (février 2017 probable). | `2017-consentement-a-l-impot.html` |
| Une réforme rampante pour les infortunés de l'ISF (2006) | Numéro, date exacte, pages (début juin 2006). | `2006-nouvelles-fiscales-reforme-rampante-isf.html` |
| Halte aux délateurs ! (2007) | Numéro, date exacte, page (rentrée 2007). | `2007-nouvelles-fiscales-halte-aux-delateurs.html` |
| L'imposition des gains latents… (2008) | Numéro, date exacte, page. | `2008-nouvelles-fiscales-imposition-gains-latents.html` |
| Attali : le rapport Attila pour les assureurs ? (2008) | Numéro, date exacte (1er trimestre 2008). | `2008-nouvelles-fiscales-rapport-attila.html` |
| Réforme de la fiscalité du patrimoine : un vrai tango fiscal (2011) | Numéro, date exacte, page (vers juillet 2011). | `2011-nouvelles-fiscales-tango-fiscal.html` |
| TEPA passée à trépas (2012) | Numéro, date exacte (début 2012). | `2012-nouvelles-fiscales-tepa-passee-a-trepas.html` |
| La loi fiscale victime de la poliorcétique (2013) | Numéro, date exacte, page (après le 18/10/2013). | `2013-nouvelles-fiscales-loi-fiscale-poliorcetique.html` |
| Investissement forestier : une niche en bois dur (2014) | Numéro, date exacte, page (après le 25/07/2014). | `2014-nouvelles-fiscales-investissement-forestier.html` |
| Pour un bonheur fiscal intérieur brut (2015) | Numéro, date exacte, pages (après février 2015). | `2015-nouvelles-fiscales-bonheur-fiscal-interieur-brut.html` |

**Années à vérifier dans `publications.html`** (entretiens en ligne, commentaire `<!-- année à vérifier -->`) :
- [ ] « Les standards historiques de la relation client sont bouleversés » (Décideurs Magazine)
- [ ] « Une grande structure peut avoir l'esprit start-up » (AXA Wealth Europe)
- [ ] « La force du contrat luxembourgeois est sa capacité à s'adapter à la mobilité des clients » (Décideurs Magazine)

## 4. Points de texte à confirmer

- [ ] **AGEFI Luxembourg, oct. 2024** : « entre 15 et 20 milliards de dollars » est repris tel qu'imprimé.
      S'agit-il plutôt de milliers de milliards ?
      → `2024-agefi-luxembourg-transhumance.html`
- [ ] **dénoncetaconvention.com (Actes pratiques n° 4, 2017)** : la note 1 porte « fraude fiscaleÉvitement fiscal »
      dans l'original, transcrit « fraude fiscale/évitement fiscal ». Les références des notes 5
      (« CE, 11 avr. 2014, n° 62237 ») et 6 (« n° 337565 ») sont à confirmer.
      → `2017-actes-pratiques-denoncetaconvention.html`
- [ ] **« Jurisprudences patrimoniales… » (Actes pratiques, 2019)** : « 83,07 % » et la note 8 (« n° 17-20.556 ») sont
      à confirmer.
      → `2019-actes-pratiques-jurisprudences-patrimoniales.html`
- [ ] **Nouveaux paradigmes (2021)** : la coquille « sévices administratifs » est conservée (jeu de mots probable).
      À confirmer.

## 5. Hors articles (rappel de `CLAUDE.md`)

- [ ] Fin de période AXA Wealth Europe dans la frise du Parcours.
- [ ] Mentions légales et réglementaires `[À compléter]` (SIREN, ORIAS, CIF/AMF, RC pro, médiateur…) : **bloquant pour la mise en ligne**.
- [ ] Téléphone (bloc commenté dans Contact).
