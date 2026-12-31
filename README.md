# LabScan — visites des laboratoires

Petite application pour suivre chaque laboratoire visité pour LabScan : contact, matériel du microscope, méthode de référence (CASA, manuel), autorisation écrite (loi 18-07), données à collecter et notes datées.

- `app.html` : la page (version en ligne sur claude.ai, données partagées entre vos appareils).
- `index.html` : la même page, autonome. Ouverte en local ou sur GitHub Pages, elle garde les fiches **dans ce navigateur seulement** : utilisez « Sauvegarde JSON » et « Importer JSON » pour les déplacer.

**Aucune donnée patient ici.** Seulement les laboratoires et l’avancement. Les données des patients restent sur clé USB ou dans une archive chiffrée, jamais dans ce dépôt.

Après une modification de `app.html`, régénérez `index.html` (même contenu entouré de `<!doctype html>…<body>`).
