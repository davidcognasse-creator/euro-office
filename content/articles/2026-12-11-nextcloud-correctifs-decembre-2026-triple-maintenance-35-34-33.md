---
title: "Nextcloud publie sa vague de correctifs de décembre : trois branches actives mises à jour le 10 décembre"
date: 2026-12-11
description: "Nextcloud a publié hier les versions 35.0.4, 34.0.7 et 33.0.12 pour ses trois branches encore supportées. Ces correctifs de maintenance consolident la plateforme sur laquelle repose l'écosystème Euro-Office à l'approche des fêtes."
kicker: "Actualité"
author: "Rédaction (veille assistée par IA)"
tags: Nextcloud, maintenance, Hub 26
source: "Nextcloud Community Forum"
sourceUrl: "https://help.nextcloud.com/t/final-releases-of-35-0-4-34-0-7-and-33-0-12/253369"
---

Le 10 décembre 2026, Nextcloud a publié simultanément trois nouvelles versions de maintenance pour l'ensemble de ses branches encore sous support actif. 
Les mises à jour concernent Nextcloud Hub 26 Winter (version 33.0.12), Hub 26 Spring (version 34.0.7) et Hub 26 Summer (version 35.0.4).
 Un mouvement coordonné qui consolide, à quelques semaines des fêtes, la plateforme sur laquelle s'appuie Euro-Office.

## Trois branches, un même objectif : stabilité et sécurité


Nextcloud recommande vivement à tous les administrateurs utilisant Hub 26 Winter, Spring ou Summer de mettre à jour vers les versions 33.0.12, 34.0.7 ou 35.0.4 respectivement, ces correctifs embarquant d'importants correctifs de bugs, des améliorations de stabilité et des mises à niveau de sécurité.


Le détail du changelog illustre la profondeur du travail effectué. 
Parmi les corrections notables figure notamment un correctif de connexion par e-mail (`Fix(login): Fix login via email`), un problème affectant la gestion des tokens de session expirés, ainsi qu'un lot groupé baptisé « Omnibus december 2026 » intégré aux trois branches.
 Du côté de l'éditeur de texte collaboratif Nextcloud Text — l'une des briques de Nextcloud Office au cœur d'Euro-Office —, 
des correctifs portent sur le rendu des notes de bas de page, la gestion de la base de données IndexedDB lors de la fermeture de l'éditeur, et la résolution des erreurs de synchronisation après une tentative de reprise.



Ces versions mineures se concentrent prioritairement sur la correction des vulnérabilités de sécurité et des bugs fonctionnels, sans remaniement majeur susceptible de mettre en péril les données des utilisateurs. Nextcloud souligne que son processus de test et de validation rend la mise à jour vers ces versions mineurs généralement fluide et fiable.


## Un calendrier de release bien huilé

Cette livraison s'inscrit dans la cadence mensuelle désormais bien établie de Nextcloud. 
Les nouvelles versions majeures sont publiées tous les quatre mois et supportées pendant un an grâce à des versions de maintenance mensuelles.
 Les release candidates de ce cycle de décembre avaient été annoncées dès le 3 décembre, 
avec une première RC pour chacune des trois branches et une date de sortie finale annoncée pour le 10 décembre 2026.



Les versions désormais en vigueur sont donc : 35.0.4 (sorti le 10 décembre 2026) pour Hub 26 Summer, 34.0.7 (10 décembre 2026) pour Hub 26 Spring, et 33.0.12 (10 décembre 2026) pour Hub 26 Winter.
 À noter que 
le cycle Hub 26 Winter (v33) touche à sa fin de vie en février 2027
, ce qui fait de cette version 33.0.12 l'une des dernières pour cette branche.

## Mise en perspective : un socle stabilisé avant Hub 27 Winter

Pour l'écosystème Euro-Office, ces correctifs arrivent à un moment stratégique. 
La prochaine version majeure, Nextcloud 36 dit Hub 27 Winter, est inscrite au calendrier pour le 17 février 2027.
 
Le gel de l'API externe est planifié dès le 8 janvier 2027
, ce qui laisse moins de deux mois aux administrateurs pour migrer vers des branches encore pleinement supportées.

La vague de correctifs de décembre constitue ainsi un signal clair : Nextcloud maintient une discipline de release rigoureuse jusqu'à la ligne d'arrivée, garantissant aux déploiements Euro-Office — qu'ils soient hébergés chez IONOS, en auto-hébergement ou au sein d'administrations publiques — une plateforme stable pendant la période de transition vers Hub 27 Winter.
