---
title: "Nextcloud publie ses correctifs de janvier et Hub 27 Winter entre en phase bêta"
date: 2027-01-01
description: "Le 14 janvier, Nextcloud déploie simultanément ses mises à jour de maintenance pour les trois branches actives (35.0.5, 34.0.8, 33.0.13) et franchit une étape clé dans le développement de Hub 27 Winter, dont la Beta 2 sort le même jour."
kicker: "Actualité"
author: "Rédaction (veille assistée par IA)"
tags: Nextcloud, Hub 27 Winter, mise à jour
source: "GitHub – Nextcloud Release Schedule / nextcloud.com"
sourceUrl: "https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule"
---

Le 14 janvier 2027 s'annonce comme une journée charnière pour l'écosystème Nextcloud — et, par ricochet, pour Euro-Office qui repose sur cette plateforme. Deux événements distincts se télescopent : la vague mensuelle de correctifs sur les branches stables et le passage en Beta 2 de la prochaine version majeure, Hub 27 Winter (Nextcloud 36).

## Trois branches actives consolidées en un seul mouvement


Selon le calendrier officiel publié sur le wiki GitHub de Nextcloud, les versions 35.0.5 (Hub 26 Summer), 34.0.8 (Hub 26 Spring) et 33.0.13 (Hub 26 Winter) sont toutes programmées pour le 14 janvier 2027.
 
Nextcloud publie de nouvelles versions majeures tous les quatre mois et assure leur support pendant un an via des mises à jour de maintenance mensuelles, qui ciblent l'ensemble des bogues critiques connus et des problèmes de sécurité.


La synchronisation des trois branches en une journée est devenue la signature des vagues de maintenance de Nextcloud. 
Le fichier `release-schedule.json` du dépôt officiel `nextcloud-releases` confirme les dates : `Nextcloud 33.0.13`, `34.0.8` et `35.0.5` sont toutes fixées au `2027-01-14`.
 Pour les administrateurs d'instances hébergeant Euro-Office via IONOS Nextcloud Workspace ou en auto-hébergement, ces correctifs constituent le rendez-vous mensuel incontournable de stabilisation de la plateforme.

Il convient de noter que 
la branche 33 (Hub 26 Winter) est supportée jusqu'en février 2027 uniquement
 : cette version 33.0.13 sera donc l'une des dernières mises à jour de maintenance pour cette branche, qui atteindra sa fin de vie le 17 février prochain — le jour même du lancement de Hub 27 Winter.

## Hub 27 Winter : la Beta 2 marque le gel des fonctionnalités

En parallèle des correctifs, le développement de Nextcloud 36 (Hub 27 Winter) franchit le même 14 janvier une étape décisive avec la sortie de sa Beta 2. 
Les jalons intermédiaires comprennent un gel de l'API externe le 8 janvier, une première bêta et un gel des fonctionnalités le 12 janvier, puis la première Release Candidate le 26 janvier.
 La Beta 2 du 14 janvier consolide ainsi le périmètre fonctionnel définitif de la version.


Nextcloud annonce que Hub 27 Winter apportera des nouveautés dans les domaines des automations, de l'IA, de Nextcloud Office et de la gouvernance.
 
Le milestone Nextcloud 36 sur GitHub comptait déjà 745 issues fermées et 534 encore ouvertes fin novembre, mais une fonctionnalité fusionnée dans le code de développement ne constitue pas une promesse de livraison, la date de gel étant fixée au 12 janvier.



Le changelog officiel de Nextcloud mentionne d'ores et déjà, parmi les changements intégrés, la suppression formelle du support 32 bits pour Hub 27 Winter.
 Un signal fort pour les administrateurs qui maintiendraient encore des infrastructures héritées.

## Ce que cela change pour Euro-Office

Le planning de janvier confirme une double dynamique pour l'écosystème Euro-Office. D'un côté, la maintenance régulière des branches en production garantit la stabilité des déploiements existants — qu'il s'agisse des établissements scolaires néerlandais, des Länder allemands ou des instances IONOS. De l'autre, Hub 27 Winter entre dans sa dernière ligne droite : 
après les quatre bêtas de janvier, la RC1 est attendue le 26 janvier, suivie de trois autres candidates jusqu'au 11 février, avant la version finale le 17 février 2027.



Partout en Europe et au-delà, des particuliers, des écoles, des entreprises et des administrations publiques migrent hors des plateformes qu'ils ne contrôlent pas, poussés par des préoccupations de confidentialité, la dépendance aux fournisseurs, des hausses de tarifs imprévues et des conditions générales changeant du jour au lendemain
 — un contexte qui donne à chaque mise à jour de Nextcloud une portée stratégique bien au-delà du simple correctif logiciel.
