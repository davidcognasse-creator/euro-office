---
title: "ONLYOFFICE Docs 10.0.5 : 570 correctifs et 292 patchs de sécurité pour le moteur amont d'Euro-Office"
date: 2026-12-18
description: "ONLYOFFICE a publié le 15 décembre une mise à jour de maintenance massive pour Docs 10.0, corrigeant 570 bogues dont 292 failles de sécurité. Une version critique pour l'écosystème Euro-Office, qui repose sur ce moteur d'édition documentaire."
kicker: "Sortie"
author: "Rédaction (veille assistée par IA)"
tags: ONLYOFFICE, sécurité, mise à jour
source: "ONLYOFFICE Blog"
sourceUrl: "https://www.onlyoffice.com/blog/2026/12/onlyoffice-docs-10-0-5"
---

## Une mise à jour de maintenance hors norme

Trois jours avant la date butoir fixée par la CISA pour corriger la faille CVE-2026-142119 dans ONLYOFFICE Workspace, l'éditeur a simultanément publié une mise à jour de maintenance d'envergure inhabituelle pour son moteur d'édition documentaire. 
ONLYOFFICE Docs 10.0.5, disponible depuis le 15 décembre 2026, embarque 570 correctifs de bogues, dont 292 qualifiés de correctifs de sécurité, et ajoute plus de 40 nouvelles langues d'interface.



Pour les intégrateurs qui embarquent ONLYOFFICE Docs dans leurs propres produits ou le connectent à un système de gestion documentaire, la moitié de la release est consacrée au durcissement du moteur.
 Un signal fort dans un contexte où le composant est utilisé à très grande échelle — y compris comme moteur amont de la suite bureautique souveraine Euro-Office.


La mise à jour 10.0.5 est disponible pour les éditions Docs Enterprise, Docs Developer et Cloud.
 
Pour le cloud, le déploiement s'effectuera dans les prochains jours selon la note de version officielle.


## Ce que contiennent les 292 correctifs de sécurité


L'éditeur regroupe les correctifs en blocs thématiques ; le premier cible l'exécution de scripts, avec notamment le blocage de multiples variantes XSS dans les dialogues, hyperliens, plugins, macros, commentaires, formulaires et éléments d'interface.



Dans la section mémoire et parseurs, ONLYOFFICE corrige des lectures et écritures hors limites, des erreurs use-after-free et double free, ainsi que des problèmes de récursion et d'épuisement de la pile.
 
Des correctifs touchent également l'échappement XML manquant lors de la sauvegarde de fichiers DOCX, ODT, ODS et FB2, ainsi qu'une injection de script via les champs de texte d'espace réservé dans les formulaires PDF.


Du côté des développeurs, 
un élément notable est l'ajout d'une case à cocher de confirmation dans l'avertissement affiché avant l'ouverture d'un lien potentiellement dangereux
 — une mesure de sécurité comportementale simple mais efficace.

## Ce que cela signifie pour Euro-Office

ONLYOFFICE Docs constitue l'un des moteurs d'édition documentaire sur lequel Euro-Office s'appuie dans son architecture. 
La version 10.0.5 démontre que l'éditeur maintient une cadence de maintenance significative, avec près de 300 correctifs de sécurité dans une seule publication.


La coïncidence temporelle avec la crise CVE-2026-142119 — qui touche, elle, ONLYOFFICE *Workspace* et non *Docs* — n'est pas anodine : elle illustre la pression croissante qui pèse sur les composants open source à forte adoption dans les infrastructures européennes. 
La note de version regroupe les travaux de sécurité en neuf domaines, sans identifiants CVE individuels ni scores de sévérité publiés
, une pratique qui pourrait interroger les responsables sécurité souhaitant évaluer précisément leur exposition résiduelle.

Pour les administrateurs qui déploient Euro-Office en mode auto-hébergé ou via IONOS Nextcloud Workspace, la mise à jour vers Docs 10.0.5 s'impose comme une priorité de fin d'année — d'autant que 
la version 10.0.5 du client de bureau ONLYOFFICE Desktop a été publiée le 17 décembre 2026
, complétant ainsi la vague de déploiement tous canaux. La communauté Euro-Office devra suivre de près l'intégration de ce patch dans les prochaines livraisons de la suite souveraine.
