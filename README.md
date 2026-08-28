# UTM Campaign Builder

Générateur de liens UTM pour le suivi des campagnes dans Google Analytics 4.
Un seul fichier HTML, aucune dépendance, aucun backend.

## Utiliser l'outil

Ouvrez `index.html` dans un navigateur, ou publiez-le pour toute l'équipe (voir plus bas).

- **Un lien** — composition guidée, structure du lien affichée paramètre par paramètre, contrôle qualité et prédiction du groupe de canaux GA4.
- **Par lot** — croise pages × paires source/canal × variantes, export CSV.
- **Bibliothèque** — conserve les liens validés, export CSV pour partage.

## Publier sur GitHub Pages

Settings → Pages → Source : `Deploy from a branch`, branche `main`, dossier `/ (root)`.
L'outil est alors accessible à `https://<compte>.github.io/utm-campaign-builder/`.

## Ce que l'outil vérifie

Absence de source, de canal ou de campagne · casse et accents qui dédoublent les lignes
dans les rapports · canal non reconnu par GA4 · `utm_medium=newsletter` non identifié
comme e-mail · source identique au canal · `utm_term` hors levier payant · marquage
manuel sur Google Ads qui écrase le gclid · absence d'`utm_id` pour l'import des coûts ·
données personnelles dans un paramètre · `utm_*` en doublon dans l'URL de destination ·
longueur excessive du lien.

Les paramètres dynamiques des plateformes publicitaires (`{{site_source_name}}` chez
Meta, ValueTrack chez Google Ads) sont préservés par la normalisation.

## Limites

Le groupe de canaux est calculé avec les **règles par défaut** de GA4. Si votre propriété
utilise des groupes de canaux personnalisés, la prédiction ne les reflète pas.

L'outil est mono-utilisateur : la bibliothèque est locale au navigateur. Un référentiel
de campagnes partagé demanderait un backend.
