# Studio Reels Suisse

Site vitrine (français et anglais) de Studio Reels Suisse, à Tavannes, Suisse.

- URL publique : https://lepaniersuisse-cmd.github.io/studio-reels-suisse/
- Hébergement : GitHub Pages (gratuit), dépôt public `lepaniersuisse-cmd/studio-reels-suisse`
- Aucun traceur, polices auto-hébergées, pas de nom de domaine payant

## Offres

Dix-huit offres sont publiées, en francs suisses (CHF) :

- **Dix offres payables en ligne**, par carte, via un lien de paiement Stripe (mode réel). Le travail démarre après réception du paiement et de tous les éléments du brief. Les délais sont en jours ouvrables et courent à compter de cette réception, pas du paiement.
- **Trois offres sur devis**, après validation du brief : Pack 25 visuels réseaux sociaux (290 CHF), site vitrine une page (790 CHF) et audit SEO (290 CHF). Le devis confirme le contenu, le délai et le prix. Les liens de paiement Stripe de ces trois offres existent toujours, mais ne sont plus proposés sur le site.
- **Deux offres facturées sur demande par e-mail**, sans lien de paiement sur le site : Remise en ordre express (jusqu’à 5 corrections de textes de remplissage, liens, adresses e-mail d’exemple, titres de page ou libellés de boutons restés du modèle), 79 CHF, 3 jours ouvrables, une série de corrections — pas de refonte (aucun changement de design ni de structure, pas de nouveau texte rédigé au-delà du remplacement), aucun résultat de visites ou de classement promis ; et le Bilan de visibilité en ligne, 149 CHF, 3 jours ouvrables, rapport PDF en français (voir `audit.html`). Aucun résultat de visites, de classement ou de ventes promis.
<!--mini:readme-->
- **Trois offres de miniatures YouTube**, commandées pour le moment par e-mail (lien de paiement Stripe unique par commande, payable à l'avance), en attendant leurs Payment Links : 1 miniature 29 CHF, pack test A/B (3 versions) 69 CHF, 10 miniatures par mois 199 CHF (abonnement). Script d'intégration : `/workspace/studio-reels-miniatures/site-integration/apply.py`.
<!--/mini:readme-->
S’y ajoute une option facturée sur demande par e-mail, sans lien de paiement sur le site : correction des liens du modèle (jusqu’à 3 liens), 39 CHF, 2 jours ouvrables.

Délais des formules à délai fixe (première version) :

- Pack 10 Reels par mois : 7 jours ouvrables après réception des rushs (590 CHF par mois, abonnement)
- 1 Reel test : 4 jours (49 CHF)
- 3 Reels de démarrage : 5 jours (139 CHF)
- Logo simple : 2 jours (79 CHF)
- 10 visuels réseaux sociaux : 5 jours (129 CHF)
- Sous-titres français d’une vidéo : 2 jours (49 CHF)
- Autres langues de sous-titrage (anglais, allemand, portugais du Brésil) : sur devis, délai confirmé dans le devis, au moins 4 jours ouvrables. L’italien n’est pas proposé.
- Fiche Google optimisée (sans SEO local) : 10 jours (129 CHF)
- Mini-site d’une page : 5 jours (249 CHF)
- Remise en ordre express : 3 jours (79 CHF), à compter de la réception des accès et des contenus corrects
- Bilan de visibilité en ligne : 3 jours (149 CHF), à compter de la réception du paiement et de tous les éléments du formulaire
- 1 miniature YouTube : 3 jours (29 CHF) ; pack test A/B : 3 jours (69 CHF) ; 10 miniatures par mois : 3 jours par miniature (199 CHF par mois)
- Fiche Google + SEO local (290 CHF) et logo + charte graphique (390 CHF) : délai communiqué dans l’e-mail de brief, avant le début du travail

Les conditions détaillées (livrables, séries de corrections, remboursements) figurent dans `cgv.html` et `remboursement.html`.

## Pages légales

Les pages CGV, remboursement, confidentialité et mentions légales sont des brouillons à faire relire par Didier Jean avant de les considérer comme définitifs. Elles ne sont pas marquées comme brouillons sur le site public.

## Modifier le site

Les fichiers sources sont statiques (HTML/CSS), en français à la racine et en anglais dans `en/`. Après modification, un envoi sur la branche `main` met le site à jour sur GitHub Pages.

## SEO et GEO

- Chaque page a un titre, une description, un lien canonique, des balises Open Graph et Twitter propres ; la page 404 est en `noindex`.
- L’accueil (FR et EN) a un seul `h1`, un bloc « en bref » (qui, quoi, pour qui, où, prix, délai) et des données structurées JSON-LD (ProfessionalService, offres avec les prix du site, WebSite, WebPage). Aucune note ni avis inventé.
- `faq.html` et `en/faq.html` : questions et réponses construites uniquement à partir du site, des CGV et de la politique de remboursement (balisage FAQPage).
- `llms.txt` résume les offres pour les moteurs de réponse IA ; en cas de divergence, `cgv.html` fait foi.
- `sitemap.xml` avec `lastmod` et alternatives de langue. Aucun outil de statistiques n’est installé : tous les compteurs gratuits demandent un compte.
- À chaque changement de prix ou de délai, mettre à jour ensemble : `index.html`, `en/index.html`, `audit.html`, `en/audit.html`, `cgv.html`, `en/cgv.html`, `faq.html`, `en/faq.html`, `llms.txt`.
- L’exemple de bilan publié est `exemple-audit.pdf` (exemple fictif réalisé par le studio). Ne jamais publier un rapport nominatif.
