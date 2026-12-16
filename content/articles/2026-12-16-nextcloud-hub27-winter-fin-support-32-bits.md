---
title: "Hub 27 Winter sonnera le glas du support 32 bits dans l'écosystème Nextcloud — et Euro-Office avec"
date: 2026-12-16
description: "Nextcloud a officialisé début décembre l'abandon définitif du support des systèmes 32 bits à partir de Hub 27 Winter (v36), prévu le 17 février 2027. Un avertissement est désormais intégré aux vérifications de configuration des branches actives."
kicker: "Actualité"
author: "Rédaction (veille assistée par IA)"
tags: Nextcloud, Hub 27 Winter, 32 bits
source: "GitHub — nextcloud/server"
sourceUrl: "https://github.com/nextcloud/server/issues/63411"
---

## Une rupture technique annoncée depuis longtemps, formalisée début décembre

Ce n'est pas une surprise, mais c'est désormais officiel et inscrit dans le code : 
un avertissement dans les vérifications de configuration de Nextcloud indique que **Hub 27 Winter (v36) ne devrait plus fonctionner sur les systèmes 32 bits**.
 La décision a été actée via le correctif `#61537`, d'abord intégré à la branche 35 (Hub 26 Summer), puis 
rétro-porté en version 34.0.4 via le commit `#63387`
, selon une mise à jour de statut publiée le 3 décembre 2026 sur le dépôt GitHub officiel.


Le fil de discussion à l'origine de cette décision avait été ouvert dès le 19 août 2026, au motif que le support 32 bits posait des défis croissants et qu'il était temps de trancher.
 La feuille de route initiale était claire : 
à partir de la version 35 (Hub 26 Summer), un avertissement serait affiché, Hub 26 Summer restant la **dernière version officiellement supportée** sur les architectures 32 bits.



Le calendrier de maintenance de Nextcloud confirme que Hub 27 Winter correspond à la version 36.0.0, dont le lancement est programmé pour le 17 février 2027.


## Ce que cela signifie pour les administrateurs Euro-Office

Pour les organisations qui déploient Euro-Office via Nextcloud — que ce soit en auto-hébergement, via IONOS Nextcloud Workspace ou dans un contexte scolaire —, ce changement impose une vérification préalable de l'infrastructure. 
Le support 32 bits était déjà fragilisé depuis plusieurs années, notamment parce que les applications Nextcloud Office CODE App et News ne le prenaient plus en charge.



Les administrateurs qui resteraient sur Hub 26 Summer bénéficieront tout de même de mises à jour de sécurité jusqu'en octobre 2027 environ
, ce qui laisse une fenêtre de migration raisonnable. 
Nextcloud ne cassera pas le support 32 bits immédiatement : les mises à jour de bibliothèques et les optimisations de performance ne seront réellement fusionnées que vers la fin de l'année, pour laisser quelques mois supplémentaires de discussion et d'adaptation.


Le changelog de décembre confirme par ailleurs que 
la mention de suppression du support 32 bits pour Hub 27 Winter a été intégrée dans les correctifs de maintenance publiés le 10 décembre 2026
, touchant les trois branches actives simultanément.

## Mise en perspective

Cette décision s'inscrit dans une tendance de fond : Nextcloud — et par extension Euro-Office — monte en gamme et cible des environnements professionnels, institutionnels et gouvernementaux disposant d'infrastructures modernes. 
Partout en Europe et au-delà, des utilisateurs domestiques, des écoles, des entreprises et des administrations publiques migrent vers des plateformes qu'ils contrôlent, en réponse à des inquiétudes sur la vie privée, le verrouillage propriétaire et des hausses tarifaires imprévisibles.
 Dans ce contexte, maintenir un support 32 bits représentait un coût de développement difficile à justifier face à une base installée marginale.

Pour les rares organisations encore sur des machines 32 bits — souvent des équipements anciens dans des collectivités ou des établissements scolaires à budget contraint —, le message est sans ambiguïté : la migration vers une architecture 64 bits est désormais incontournable avant le 17 février 2027 pour continuer à bénéficier d'Euro-Office dans un environnement Nextcloud à jour.
