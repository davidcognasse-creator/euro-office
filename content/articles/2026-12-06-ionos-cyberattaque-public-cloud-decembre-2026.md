---
title: "Cyberattaque chez IONOS : l'infrastructure de Nextcloud Workspace et d'Euro-Office secouée"
date: 2026-12-06
description: "IONOS a confirmé le 2 décembre 2026 un accès non autorisé à sa Public Cloud, entraînant des perturbations sur plusieurs services — dont Nextcloud Workspace, socle d'hébergement d'Euro-Office."
kicker: "Actualité"
author: "Rédaction (veille assistée par IA)"
tags: IONOS, cybersécurité, Nextcloud Workspace
source: "nolimitcloud.eu / Golem.de"
sourceUrl: "https://nolimitcloud.eu/blogs/tech-news/ionos-cyberattack-public-cloud-outage"
---

Mauvaise nouvelle pour l'écosystème souverain européen en ce début de décembre : IONOS, l'un des piliers d'infrastructure d'Euro-Office via son offre Nextcloud Workspace, traverse une crise de sécurité sérieuse. 
La société a confirmé qu'une cyberattaque est à l'origine de la panne qui frappe sa Public Cloud depuis fin novembre, indiquant à heise security que ses systèmes de sécurité avaient identifié un accès non autorisé, et qu'elle avait restreint certains services à titre préventif pendant l'enquête.


## Des perturbations depuis le 29 novembre

Les premiers signaux ont précédé la communication officielle de plusieurs jours. 
Les passerelles VPN sont hors ligne depuis le matin du 29 novembre ; les serveurs cloud, les instances VPS et le Cloud Panel étaient encore listés comme partiellement indisponibles le 2 décembre, et le plan de contrôle Kubernetes a alterné entre indisponible et dégradé.



Les perturbations touchent cinq pays : l'Allemagne, la France, le Royaume-Uni, l'Espagne et les États-Unis.
 Côté français, 
ce 3 décembre, plusieurs services cloud d'IONOS demeuraient perturbés, notamment au sein de sa région parisienne.


La page de statut officielle d'IONOS Cloud faisait état, au plus fort de l'incident, 
de pannes partielles sur Cloud Server, VPS, Cloud Panel, Customer Service, Support Tool et l'éditeur MyWebsite.


## Ce qu'IONOS a dit — et ce qu'il n'a pas dit

Dans sa déclaration rapportée par Golem.de, le porte-parole d'IONOS a indiqué : 
« Nos systèmes de sécurité ont identifié un accès non autorisé à notre Public Cloud. Nous avons immédiatement pris des mesures pour protéger nos clients et nos systèmes internes. Cela implique notamment que nous avons restreint certains services par précaution. »



IONOS n'a pas précisé combien de clients sont affectés, si des données ont été exfiltrées, ni quand l'ensemble des services sera rétabli.
 
Plusieurs zones d'ombre subsistaient encore au 3 décembre : la société n'a pas expliqué comment l'accès s'est produit ni à quelle date il a commencé.


Du côté des conséquences pour les données clients, 
aucun accès non autorisé, modification ou exfiltration de données clients n'avait été établi, mais une capacité d'audit rétrospective limitée signifiait que l'exposition de données de sites web, de sauvegardes, d'informations personnelles ou d'identifiants de systèmes tiers connectés ne pouvait pas être écartée.


## Un coup dur pour la narrative souveraine d'Euro-Office

L'incident tombe au mauvais moment pour l'écosystème Euro-Office. IONOS est non seulement l'un des membres fondateurs de la coalition Euro-Office, mais aussi l'hébergeur officiel de Nextcloud Workspace — l'offre commerciale au cœur du déploiement grand public et professionnel d'Euro-Office. La page de statut d'IONOS Cloud indiquait, en creux, que 
Nextcloud Workspace demeurait opérationnel
 pendant l'incident, ce qui constitue un signal rassurant, même partiel.

Il n'en reste pas moins que cet épisode soulève des questions sur la résilience de l'infrastructure choisie pour porter la promesse de souveraineté numérique européenne. Pour les décideurs IT qui hésitaient encore entre un hébergement IONOS et une installation auto-hébergée, l'incident pourrait peser dans la balance — dans un sens comme dans l'autre : si Nextcloud Workspace a tenu, c'est aussi la preuve d'une certaine compartimentation ; si l'enquête devait révéler une exposition plus large, les partisans de l'auto-hébergement total n'en sortiront que renforcés dans leur position.
