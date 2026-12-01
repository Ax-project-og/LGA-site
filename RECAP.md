# Récap : où on en est (29/11/2026)

## Fait aujourd'hui
- **Accueil** : la piste C est appliquée à `index.html`, avec la nouvelle photo (`portrait.jpg` + `portrait-vignette.jpg`). Commit `ae373fb`, **non poussé**.
- **Accueil, modifs non commitées** :
  - intro (« directeur juridique et fiscal banque et assurance, directeur de gestion privée ») ;
  - barre du menu foncée dès l'arrivée ;
  - 4 métiers, 4 places (France, Belgique, Luxembourg, Monaco) ;
  - « Docteur en droit » retiré.
- **Domaine → Cloudflare (en cours)** :
  1. `lg-advisory.eu` ajouté à Cloudflare par **Connect** (offre Free). Le domaine reste acheté chez OVH.
  2. Entrées importées et toutes passées en **DNS only** (nuage gris).
  3. Ajouté à la main : 2 CNAME DKIM (`ovhmo-selector-1/2._domainkey`) et le SRV `_autodiscover._tcp`.
  4. **DNSSEC désactivé chez OVH le 29/11.**
  5. « Continue to activation » cliqué : Cloudflare affiche les 2 serveurs DNS à mettre chez OVH.

## Bascule DNS : TERMINÉE (01/12/2026)
- Les serveurs DNS ont été remplacés chez OVH par ceux de Cloudflare (visibles sur la page *Overview* du domaine dans Cloudflare).
  Le domaine est **Active** sur Cloudflare.
- Tests OK : la page « en construction » s'affiche toujours, et contact@ reçoit et envoie.
- Désormais, **toute entrée DNS se gère dans Cloudflare**, plus dans la zone OVH.

## Ensuite (dans l'ordre)
1. ~~Commiter et pousser les modifs de l'accueil~~ : fait (f1b8f54).
2. ~~Formulaire~~ : **fait (01/12/2026)**. Turnstile (Site key dans `contact.html`, secret `TURNSTILE_SECRET` en type *Secret* dans le Worker,
   hostnames du widget : adresse workers.dev + lg-advisory.eu) et Brevo (domaine authentifié, DNS dans Cloudflare,
   expéditeur `site@lg-advisory.eu`, clé API `BREVO_API_KEY` limitée aux e-mails transactionnels).
   Les variables du Worker doivent être de type **Secret** : les variables *Text* sont effacées à chaque redéploiement.
3. En option : réactiver DNSSEC depuis Cloudflare (code DS à recopier chez OVH).
4. Mise en ligne sur `lg-advisory.eu` (*Custom domain* du Worker) **seulement une fois les `[À compléter]`
   des mentions légales remplis**.
