---
title: "La documentation Nextcloud efface ONLYOFFICE : Euro-Office et Collabora seules solutions reconnues"
date: 2026-12-22
description: "Une issue ouverte le 20 décembre sur GitHub pointe une incohérence révélatrice : le manuel d'administration Nextcloud ne liste plus qu'Euro-Office et Collabora Online, tandis qu'ONLYOFFICE reste cité en exemple dans une page développeur obsolète."
kicker: "Actualité"
author: "Rédaction (veille assistée par IA)"
tags: Nextcloud, ONLYOFFICE, documentation
source: "GitHub — nextcloud/documentation"
sourceUrl: "https://github.com/nextcloud/documentation/issues/16243"
---

Neuf mois après la suspension du partenariat entre Nextcloud et ONLYOFFICE, une nouvelle pierre vient s'ajouter à l'édifice : la documentation officielle de Nextcloud a discrètement consacré le duopole **Euro-Office / Collabora Online**, et un contributeur l'a officiellement signalé le 20 décembre 2026.

## Une issue GitHub qui dit tout


Ouverte le 20 décembre 2026, l'issue #16243 du dépôt `nextcloud/documentation` pose une question simple : ONLYOFFICE devrait-il encore figurer en exemple sur la page « Monétiser votre app » ? Son auteur rappelle que le partenariat avec ONLYOFFICE a été suspendu le 31 mars 2026.


Le fond du problème est documenté noir sur blanc dans le code source du manuel d'administration. 
Celui-ci précise désormais que Nextcloud supporte deux solutions d'édition collaborative — **Nextcloud Office** (renvoyant explicitement à la section `euro-office/index`) comme solution par défaut, et Collabora Online — et que Nextcloud Office requiert un serveur de documents **construit à partir d'Euro-Office**.



La section incriminée de la page développeur avait été ajoutée en août 2024, soit bien avant la suspension du partenariat.
 Elle n'avait simplement jamais été mise à jour depuis la rupture.

## Ce que dit la documentation depuis novembre

Cette clarification n'est pas une surprise pour qui suit l'évolution de l'écosystème. 
Le manuel d'administration de Nextcloud nomme deux solutions : Nextcloud Office (propulsé par Euro-Office) comme « solution bureautique par défaut », et Collabora Online comme « alternative pleinement supportée ».



La documentation officielle Nextcloud décrit uniquement Euro-Office et Collabora Online comme solutions bureautiques supportées, et ce depuis au moins le 10 novembre 2026.
 L'issue du 20 décembre révèle simplement qu'une page secondaire — destinée aux développeurs souhaitant monétiser leurs applications — était restée en retrait de cette évolution.

Du côté d'ONLYOFFICE, la situation reste ambiguë. 
La société a suspendu son partenariat avec Nextcloud en mars 2026 dans le contexte du fork Euro-Office, mais indiqué qu'elle continuerait à maintenir et développer son connecteur Nextcloud, sans impact pour les clients existants.


## Un signal symbolique autant que technique

Cette mise à jour documentaire, même mineure en apparence, illustre la consolidation progressive du positionnement d'Euro-Office au sein de l'écosystème Nextcloud. 
C'est ONLYOFFICE lui-même qui avait officiellement annoncé la suspension de sa collaboration avec Nextcloud le 31 mars 2026.
 Depuis, chaque nouvelle version du manuel, chaque mise à jour de référence, confirme un peu plus que le paysage bureautique de la plateforme s'est redessiné autour de deux acteurs seulement.

Pour les administrateurs, la leçon pratique est claire : si ONLYOFFICE reste techniquement utilisable via son connecteur maintenu en autonomie, il n'est plus une solution que Nextcloud recommande ni documente activement. 
Nextcloud Hub 27 Winter sera dévoilé en direct le 17 février 2027, avec un accent mis sur l'automatisation des flux de travail, l'IA locale et l'enrichissement de la suite bureautique.
 Il est probable que cette version accentuera encore l'écart entre les solutions « first-party » — Euro-Office et Collabora — et le reste du marché.
