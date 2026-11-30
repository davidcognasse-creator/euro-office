---
title: "L'app Nextcloud iOS unifie la sélection d'éditeur : Euro-Office, Collabora et ONLYOFFICE dans un seul menu"
date: 2026-11-30
description: "Un correctif mergé le 27 novembre dans l'application iOS de Nextcloud étend le bouton « Open in Office » pour proposer un sous-menu de choix entre Collabora, ONLYOFFICE et Euro-Office lorsque plusieurs suites bureautiques sont installées sur le serveur."
kicker: "Actualité"
author: "Rédaction (veille assistée par IA)"
tags: Nextcloud iOS, Euro-Office, intégration mobile
source: "GitHub – nextcloud/ios"
sourceUrl: "https://github.com/nextcloud/ios/pull/4354"
---

## Un irritant de longue date enfin corrigé

Depuis l'arrivée d'Euro-Office comme éditeur natif de Nextcloud Hub 26 Spring, les administrateurs peuvent déployer simultanément plusieurs suites bureautiques sur un même serveur Nextcloud. Sur le web, le choix entre Collabora, ONLYOFFICE ou Euro-Office est déjà possible ; sur iOS, en revanche, le comportement restait erratique : 
les fichiers ODT s'ouvraient automatiquement avec Collabora et les DOCX avec ONLYOFFICE, sans laisser à l'utilisateur la possibilité de choisir.


C'est précisément ce manque que corrige la *pull request* #4354, mergée le 27 novembre 2026 dans le dépôt officiel `nextcloud/ios`. 
Le correctif améliore la détection des types MIME — y compris les types génériques, les identifiants de types Apple et les formats optionnels — et étend le bouton « Open in Office » à l'ensemble des éditeurs disponibles : Collabora, OnlyOffice et EuroOffice.


## Un sous-menu pour garder la main

Le changement le plus visible pour l'utilisateur final est l'apparition d'un sous-menu contextuel. 
Lorsque plusieurs éditeurs sont disponibles, un sous-menu permet désormais de sélectionner lequel utiliser ; le lecteur PDF local reste quant à lui l'option par défaut lors d'un simple appui sur un fichier PDF.


Le commit ferme également un angle mort signalé de longue date : 
les erreurs d'éditeur sont désormais remontées à l'utilisateur au lieu de retomber silencieusement vers un aperçu natif ou un téléchargement, et l'aperçu local des documents téléchargés est préservé en mode hors ligne.



La clôture du ticket par l'agent de triage GitHub, le 27 novembre, confirme que le correctif est bien intégré : « Open in Office couvre désormais Collabora, OnlyOffice et EuroOffice, avec un sous-menu quand plusieurs éditeurs sont disponibles sur le serveur. »


## Ce que cela change pour l'écosystème Euro-Office

Ce correctif, discret en apparence, a une portée stratégique non négligeable. Jusqu'ici, l'expérience mobile constituait un point faible de l'écosystème Euro-Office : un utilisateur iPhone dont l'organisation avait choisi Euro-Office comme éditeur principal risquait de se retrouver redirigé vers Collabora ou ONLYOFFICE à son insu. La parité fonctionnelle avec les autres suites est désormais assurée côté iOS.


Dans l'App Store Nextcloud, l'application Euro-Office (identifiant `eurooffice`) affichait la version 11.0.6 au 8 octobre 2026, compatible avec Nextcloud 33 à 36.
 L'intégration mobile complète ce tableau en garantissant que les documents s'ouvrent bien avec l'éditeur choisi par l'administrateur — ou par l'utilisateur lui-même, selon la configuration du serveur.

Du côté de Collabora Online, concurrent direct d'Euro-Office sur la plateforme Nextcloud, 
une version preview 26.04.6.2 a été publiée le 20 novembre 2026,
 témoignant d'un rythme de livraison soutenu de part et d'autre. La bataille pour l'expérience mobile souveraine est loin d'être terminée.
