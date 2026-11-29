---
title: "Cinq failles dans ONLYOFFICE Docs : le moteur amont d'Euro-Office sous la loupe de Rapid7"
date: 2026-11-29
description: "Rapid7 a divulgué le 16 novembre cinq vulnérabilités dans ONLYOFFICE Docs, le moteur sur lequel repose Euro-Office, dont une chaîne d'exploitation permettant d'accéder aux privilèges root depuis un simple compte en lecture seule. Les correctifs existent, mais le traitement différencié de l'édition Community ravive les tensions."
kicker: "Actualité"
author: "Rédaction (veille assistée par IA)"
tags: sécurité, ONLYOFFICE, vulnérabilité
source: "Rapid7 Blog"
sourceUrl: "https://www.rapid7.com/blog/post/ve-from-view-only-access-to-container-root-five-vulnerabilities-in-onlyoffice-docs-fixed/"
---

## De lecteur passif à administrateur root : la chaîne d'exploitation décryptée

Le 16 novembre 2026, le cabinet de cybersécurité Rapid7 a rendu publics les résultats d'une recherche menée sur ONLYOFFICE Docs, le serveur documentaire qui constitue le socle technique d'Euro-Office. 
Dans le cadre de travaux initialement portés sur la suite Zimbra Collaboration, les chercheurs de Rapid7 ont identifié cinq failles permettant à un attaquant disposant d'un simple accès en lecture seule sur un document d'exécuter des commandes arbitraires du système d'exploitation en tant que `root` à l'intérieur du conteneur officiel DocumentServer.


La chaîne d'exploitation est particulièrement préoccupante par son point de départ minimaliste. 
Rapid7 a documenté cinq failles enchaînées : une lecture de fichier natif via DocBuilder avec contrefaçon de Session JWT (CVE-2026-113627), une injection de paramètre de conversion conduisant à l'exécution de code (CVE-2026-110385, CVSS 8.7), une traversée de chemin dans la sauvegarde et écriture arbitraire de fichier (CVE-2026-97727), une injection de commande dans un utilitaire d'administration (CVE-2026-113630) et une exportation non autorisée de données de document en mode lecture seule (CVE-2026-113631).



La chaîne part d'un utilisateur en mode visualisation, supposé incapable de télécharger le document, et aboutit à des privilèges `root` dans le conteneur — la dernière faille, prise isolément, permettant déjà de faire fuiter des fichiers serveur et du contenu documentaire que le lecteur n'était pas censé voir.


## Des correctifs disponibles, mais une édition Community en retard


ONLYOFFICE a confirmé le 23 octobre 2026 que les cinq failles étaient corrigées dans Document Server 10.0, et Rapid7 a accepté une date de divulgation coordonnée fixée au 16 novembre.
 Les preuves de concept (PoC) accompagnent la publication et sont accessibles publiquement sur GitHub.

Mais la divulgation a aussitôt mis en lumière un traitement à deux vitesses. 
Si les images Docker des éditions Enterprise et Developer ont été reconstruites avec le correctif Nginx dès le 19 novembre, l'image Community — présentée comme *the* ONLYOFFICE Docs open source, et vers laquelle les intégrations dirigent les auto-hébergeurs — est restée exposée à la vulnérabilité Nginx (CVE-2026-123007, dite « NGINX2Root ») sans calendrier de correction annoncé.



ONLYOFFICE a publié la version 10.0.4 Enterprise et Developer pour apporter le correctif Nginx sur Windows, Docker, Ubuntu et CentOS.
 
Pour Docker, le numéro de version est resté figé à 10.0.2 : ONLYOFFICE a corrigé la faille en reconstruisant l'image sans changer l'étiquette de version.
 Un comportement susceptible de tromper des administrateurs qui s'appuieraient sur le numéro de version pour vérifier leur niveau de correctifs.

## Ce que cela signifie pour l'écosystème Euro-Office

Euro-Office est un fork direct d'ONLYOFFICE Docs, 
décrit par Nextcloud comme « développé et gouverné en Europe ».
 Par construction, il hérite de la base de code d'ONLYOFFICE — y compris, à date de gel, des vulnérabilités qui s'y trouvent. 
Les cinq failles ont été corrigées par ONLYOFFICE dans Document Server 10.0 le 23 octobre 2026, et les PoC sont désormais publics sur le dépôt GitHub accompagnant la publication de Rapid7.


La coalition Euro-Office n'a pas encore communiqué officiellement sur l'impact de ces CVE dans sa propre branche, ni sur le calendrier d'intégration des correctifs. C'est précisément sur ce point que l'engagement de gouvernance ouverte du projet sera testé : la transparence dans la gestion des vulnérabilités héritées de l'amont est un critère décisif pour les organisations du secteur public qui évaluent la suite comme alternative souveraine à Microsoft 365.


À ce stade, aucune exploitation active n'a été établie
 par les chercheurs — mais la disponibilité publique des PoC raccourcit considérablement la fenêtre de risque pour toute instance non mise à jour. Les administrateurs de déploiements auto-hébergés d'Euro-Office ou de Nextcloud Office utilisant le moteur ONLYOFFICE Docs en version antérieure à 10.0 sont invités à vérifier leur version en priorité.
