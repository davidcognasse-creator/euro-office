---
title: "ODF toujours reléguée au second plan : la Document Foundation remet Euro-Office Desktop en cause"
date: 2026-12-04
description: "La fondation derrière LibreOffice publie une critique technique de Nextcloud Office Desktop v9.3.8 : le format OOXML de Microsoft y reste imposé par défaut, sans option pour substituer l'ODF. Elle soumet trois propositions concrètes à Nextcloud."
kicker: "Débat"
author: "Rédaction (veille assistée par IA)"
tags: ODF, format de fichier, Document Foundation
source: "Heise Online (EN)"
sourceUrl: "https://www.heise.de/en/news/DOCX-over-ODF-Document-Foundation-criticizes-Euro-Office-11545118.html"
---

Le débat sur les formats de fichier dans Euro-Office n'est pas clos — il vient même de rebondir sur un nouveau front. 
La Document Foundation (TDF), l'organisation derrière LibreOffice, s'en prend cette fois à l'application **Nextcloud Office Desktop** propulsée par Euro-Office : le logiciel crée les nouveaux documents au format OOXML (Microsoft) par défaut, sans qu'utilisateurs ni administrateurs puissent imposer l'ODF comme format standard.


La critique, publiée le 2 décembre 2026 sur Heise Online, fait suite à 
des vérifications menées par la fondation sur la version 9.3.8.0 (paquet deb x64, build du 13 novembre 2026), réalisées le 29 novembre 2026.


## Une hiérarchie de formats qui ne laisse pas le choix

Le problème n'est pas l'absence totale d'ODF dans l'application. 
La fondation souligne que le support ODF existe et fonctionne, mais qu'il est traité comme une option secondaire dont l'utilisateur ne peut pas modifier la priorité.
 Plus précisément, 
l'ODF n'apparaît que dans la boîte de dialogue « Enregistrer sous » — et encore, en troisième position, après les formats OOXML document et modèle. Aucune option ne permet d'en faire le format permanent par défaut.


La TDF pointe également une contradiction interne : 
elle renvoie à la propre comparaison des suites publiée par Nextcloud, qui positionne Euro-Office comme le choix pour la haute compatibilité Microsoft, et Collabora Online comme le choix pour un rendu ODF fidèle.
 En d'autres termes, le choix du format par défaut serait moins une contrainte technique qu'un positionnement produit assumé — ce que la fondation juge incompatible avec les ambitions de souveraineté numérique affichées par le projet.

## Trois changements demandés à Nextcloud

Face à ce constat, 
la Document Foundation avance trois modifications concrètes. D'abord, l'ODF devrait devenir le format par défaut pour les nouveaux documents, l'OOXML restant disponible pour l'échange de fichiers. Ensuite, la fondation réclame une option de configuration permettant aux utilisateurs et aux administrateurs de choisir eux-mêmes le format par défaut.
 
La fondation indique qu'elle serait favorable à un dialogue avec Nextcloud et la coalition Euro-Office pour reconsidérer ce paramètre.


## Un écho amplifié par le déploiement desktop

Ce n'est pas la première fois que la TDF s'attaque au choix du format dans Euro-Office. Elle avait déjà publié une lettre ouverte très sévère lors du lancement de la version serveur en juin 2026. Mais le passage à l'application desktop change l'échelle du problème : 
parce que l'ODF est pris en charge et que Nextcloud Office propose déjà une option orientée ODF via Collabora, la fondation estime que ce paramètre par défaut reflète un positionnement commercial plutôt qu'une limitation technique.



La Document Foundation soutient que la valeur par défaut OOXML codée en dur dans Euro-Office fragilise l'argument de souveraineté numérique des suites bureautiques open source, même si l'ODF est pleinement supporté.


La balle est désormais dans le camp de Nextcloud. Le projet Euro-Office devra choisir : assumer son positionnement « compatibilité Microsoft avant tout » — cohérent avec son objectif de réduire la friction à la migration — ou répondre aux attentes des défenseurs du standard ouvert, au risque de brouiller son message dans les appels d'offres du secteur public européen, où l'ODF reste souvent une exigence réglementaire.
