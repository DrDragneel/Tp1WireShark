# Rapport de TP : Observer HTTP, du navigateur à Wireshark
 
**Matière :** Architectures et applications web
 
**Étudiant :** DOUZAN BI TRAZIE EMMANUEL
 
**Niveau :** INGÉNIEUR 2
 
---
 
## 1. Objectif et préparation
 
### 1.1 Objectif du TP
 
Ce TP a pour but d'observer un même échange HTTP à deux niveaux :
 
- **dans le navigateur** (outils de développement, onglet Réseau), qui affiche les requêtes et réponses déjà décodées ;
- **dans Wireshark**, qui montre les paquets réellement échangés sur le réseau, couche par couche (accès réseau, IP, TCP, HTTP).
Les tests sont réalisés sur le serveur local (`http://localhost`), **sans HTTPS**, afin de voir le contenu des échanges en clair. Une étape finale montre ce que change HTTPS.
 
### 1.2 Intérêt du TP
 
Quand une page ne se comporte pas comme prévu (formulaire qui n'envoie rien, page blanche, données qui n'arrivent pas, site lent), la cause se trouve presque toujours dans ce qui a **réellement** été envoyé et reçu, et non dans ce que l'on croit avoir programmé. Le navigateur et Wireshark sont les deux outils qui permettent de le constater.
 
### 1.3 Environnement de travail
 
| Élément | Valeur |
| --- | --- |
| Système d'exploitation | Windows 11 |
| Serveur web | Apache 2.4.65 (Win64) avec OpenSSL 3.5.1 |
| Version de PHP | PHP 8.5.12 |
| Navigateur | Firefox 160.0 |
| Éditeur | Visual Studio Code |
| Dossier de l'application | [à compléter : chemin du dossier TP1_ArchWeb] |
| URL de test | `http://localhost/TP1_ArchWeb/formulaire.php` |
 
### 1.4 Pages de test créées
 
Dans VS Code, nous avons créé deux fichiers dans le dossier de l'application.
 
**`formulaire.php`** reçoit un nom en GET ou en POST et l'affiche.
 
- La ligne `$nom = $_POST['nom'] ?? $_GET['nom'] ?? '';` récupère le champ `nom` dans `$_POST`, sinon dans `$_GET`, sinon une chaîne vide. L'opérateur `??` évite une erreur si la clé n'existe pas.
- `htmlspecialchars()` protège l'affichage contre l'injection de HTML ou de JavaScript (faille XSS).
- La page contient deux formulaires identiques : l'un en `method="get"`, l'autre en `method="post"`. Le champ s'appelle `nom` dans les deux cas : c'est l'attribut `name` qui détermine le nom du paramètre transmis.
**`redirige.php`** contient `header('Location: formulaire.php'); exit;`.
 
- L'en-tête `Location` indique au navigateur d'aller chercher une autre page. Il provoque une réponse de redirection (code 302 par défaut en PHP).
- `exit` arrête le script juste après l'envoi de l'en-tête.
![Capture 1 : formulaire.php affichée dans le navigateur](captures/capture-01-formulaire.png)
 
*Figure 1 : page `formulaire.php` affichée dans le navigateur.*
 
### 1.5 Vérification
 
Nous avons vérifié que `http://localhost/TP1_ArchWeb/formulaire.php` s'affiche correctement : le titre indique « Bonjour » suivi d'un nom vide, et les deux formulaires sont présents.
 
### 1.6 Justification de la démarche
 
Observer des pages simples que l'on a écrites soi-même permet de savoir exactement ce qu'elles doivent produire. Tout écart constaté vient alors du réseau ou du serveur, et non d'un code inconnu. C'est le principe de la **reproduction minimale** : face à un bug, on crée la plus petite page qui montre le problème, ce qui permet de l'isoler, puis de le décrire à un collègue ou dans un ticket.
 
## 2. Partie 1 : Observation dans le navigateur
 
### 2.1 Ouverture de l'outil
 
Nous avons ouvert les outils de développement avec **F12**, puis l'onglet **Réseau** (*Network*). Nous avons coché deux options et laissé l'onglet ouvert pendant toute la partie :
 
- **Désactiver le cache** : le navigateur redemande tout au serveur, ce qui permet de voir son comportement réel.
- **Conserver les journaux** : les requêtes restent affichées quand la page change. Sans cela, une redirection efface ce que l'on voulait observer.
L'onglet Réseau montre chaque échange entre la page et le serveur. C'est le premier réflexe de débogage d'un développeur web : si la requête n'est jamais partie, le bug est dans le HTML ou le JavaScript ; si elle est partie et que la réponse est fausse, il est dans le PHP ou la base de données.
 
![Capture 2 : onglet Réseau avec les deux options cochées](captures/capture-02-onglet-reseau.png)
 
*Figure 2 : onglet Réseau ouvert, avec « Désactiver le cache » et « Conserver les journaux » cochés.*
 
### 2.2 Étape 1 : une requête simple
 
Nous avons chargé `http://localhost/TP1_ArchWeb/formulaire.php`. Une ligne est apparue dans l'onglet Réseau ; en cliquant dessus, nous avons relevé les informations des rubriques **En-têtes** (*Headers*) et **Réponse** (*Response*).
 
| Élément relevé | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête | `GET` |
| URL complète | En-têtes | `http://localhost/TP1_ArchWeb/formulaire.php` |
| Code de statut | En-têtes, ligne de statut | `200` |
| Version de HTTP | En-têtes | `HTTP/1.1` |
| `Host` | En-têtes de requête | `localhost` |
| `User-Agent` | En-têtes de requête | `Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:160.0) Gecko/20100101 Firefox/160.0` |
| `Content-Type` | En-têtes de réponse | `text/html; charset=UTF-8` |
| `Content-Length` | En-têtes de réponse | `387` |
| `Server` | En-têtes de réponse | `Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12` |
| Durée totale | Onglet Délais (*Timings*) | `4 ms` |
 
![Capture 3 : en-têtes de la requête et de la réponse](captures/capture-03-entetes.png)
 
*Figure 3 : rubrique En-têtes de la requête `formulaire.php` (requête et réponse).*
 
![Capture 4 : onglet Délais](captures/capture-04-delais.png)
 
*Figure 4 : onglet Délais (Timings) de la même requête.*
 
**Analyse.**
 
- **Requête.** Le navigateur a envoyé une requête `GET` en `HTTP/1.1` vers le serveur `localhost`. L'en-tête `User-Agent` l'identifie : Firefox 160 sous Windows 64 bits (le `User-Agent` affiche « Windows NT 10.0 », valeur également utilisée par Windows 11). Le serveur reçoit donc, avec chaque requête, des informations sur le client.
- **Statut.** Le code `200` signifie que le serveur a trouvé la ressource et l'a renvoyée normalement.
- **`Content-Type`.** La valeur `text/html; charset=UTF-8` indique que la réponse est du HTML encodé en UTF-8, ce qui correspond à la balise `<meta charset="UTF-8">` de la page. C'est cet en-tête qui dit au navigateur comment interpréter le contenu. Un mauvais `Content-Type` ferait afficher du HTML comme du texte brut, ou ferait échouer `response.json()` dans une API.
- **`Content-Length`.** La réponse pèse `387` octets, ce qui est cohérent avec une petite page HTML contenant un titre et deux formulaires. Une valeur à 0 ou très faible aurait signalé une erreur PHP ayant interrompu la page (la « page blanche »).
- **`Server`.** L'en-tête révèle la version d'Apache (2.4.65), le système (Win64), la version d'OpenSSL (3.5.1) et celle de PHP (8.5.12). Ces informations sont utiles à un attaquant, qui peut chercher les failles connues de ces versions ; c'est pourquoi on les masque en production (directives `ServerTokens Prod` et `expose_php = Off`).
- **Durée.** La requête a duré `4 ms` au total. Le serveur étant sur la même machine, il n'y a quasiment aucune latence réseau. L'onglet Délais permet en général de distinguer un serveur lent (long temps d'attente) d'un réseau lent (long temps de téléchargement) ; ici, la page est très légère et les deux sont négligeables.
### 2.3 Étape 2 : envoi en GET
 
Nous avons saisi le nom `DOUZAN` dans le premier formulaire, puis cliqué sur **Envoyer en GET**. La barre d'adresse affiche alors :
 
`http://localhost/TP1_ArchWeb/formulaire.php?nom=DOUZAN`
 
Dans l'onglet Réseau, nous avons ouvert la requête correspondante, puis la rubrique **Requête** (*Request*), qui détaille les paramètres transmis.
 
| Élément relevé | Valeur observée |
| --- | --- |
| Méthode | `GET` |
| URL de la requête | `http://localhost/TP1_ArchWeb/formulaire.php?nom=DOUZAN` |
| Paramètre transmis (nom = valeur) | `nom` = `DOUZAN` |
| Code de statut | `200` |
| Titre affiché par la page | `Bonjour DOUZAN` |
 
![Capture 5 : barre d'adresse après l'envoi en GET](captures/capture-05-get-url.png)
 
*Figure 5 : l'URL contient le paramètre `?nom=DOUZAN` après l'envoi du formulaire en GET.*
 
![Capture 6 : rubrique Requête de la requête GET](captures/capture-06-get-parametres.png)
 
*Figure 6 : rubrique Requête (paramètres) de la requête GET dans l'onglet Réseau.*
 
**Analyse.**
 
- **Emplacement des données.** Avec la méthode GET, les données voyagent **dans l'URL**, sous forme de chaîne de requête (`?nom=valeur`). La requête n'a pas de corps.
- **Réception côté PHP.** Le serveur les récupère dans le tableau `$_GET`. La page affiche « Bonjour DOUZAN », ce qui confirme que `$_GET['nom']` a bien été lu.
- **Rôle de l'attribut `name`.** Le paramètre s'appelle `nom` parce que le champ du formulaire a l'attribut `name="nom"`. Si cet attribut était absent ou différent, `$_GET['nom']` resterait vide : c'est un bug classique, que l'on diagnostique ici en vérifiant si le paramètre est bien présent dans l'URL et s'il porte le bon nom.
- **Conséquences pratiques.** Une URL est enregistrée dans l'historique du navigateur, les favoris et les journaux du serveur, et elle peut être partagée. GET convient donc aux recherches, aux filtres et aux pages que l'on veut pouvoir mettre en favori. Il ne faut **jamais** l'utiliser pour des mots de passe ou des données personnelles.
### 2.4 Étape 3 : envoi en POST
 
Nous avons utilisé le second formulaire, avec le nom `DOUZAN`, en cliquant sur **Envoyer en POST**. Contrairement à l'étape précédente, **l'URL n'a pas changé** : elle reste `http://localhost/TP1_ArchWeb/formulaire.php`, sans paramètre visible.
 
| Élément relevé | Valeur observée |
| --- | --- |
| Méthode | `POST` |
| URL de la requête | `http://localhost/TP1_ArchWeb/formulaire.php` |
| Données dans le corps (rubrique Requête) | `nom=DOUZAN` |
| `Content-Type` de la requête | `application/x-www-form-urlencoded` |
| `Content-Length` de la requête | `10` |
| Code de statut | `200` |
 
![Capture 7 : requête POST et son corps](captures/capture-07-post-corps.png)
 
*Figure 7 : requête POST dans l'onglet Réseau, avec le corps de la requête (rubrique Requête).*
 
![Capture 8 : en-tête Content-Type de la requête POST](captures/capture-08-post-content-type.png)
 
*Figure 8 : en-têtes de la requête POST, avec le `Content-Type` de la requête.*
 
**Analyse.**
 
- **Emplacement des données.** Avec la méthode POST, les données voyagent **dans le corps** de la requête, et non dans l'URL. C'est pourquoi la barre d'adresse n'affiche aucun paramètre.
- **Encodage.** L'en-tête `Content-Type` de la requête, `application/x-www-form-urlencoded`, indique comment les données sont encodées : c'est la valeur attendue pour un formulaire HTML classique. Les champs sont écrits sous la forme `nom=valeur`, séparés par `&`.
- **Taille du corps.** Le `Content-Length` de `10` correspond exactement aux 10 caractères du corps `nom=DOUZAN`. Cet en-tête permet au serveur de savoir combien d'octets lire après les en-têtes.
- **Réception côté PHP.** Le serveur lit ces données dans le tableau `$_POST`. La page affiche « Bonjour DOUZAN ».
- **Usage.** POST sert à tout ce qui modifie des données (inscription, commande, suppression). Il évite d'exposer les valeurs dans l'URL, l'historique et les favoris.
- **Piège classique.** Si du JavaScript envoie du JSON (`Content-Type: application/json`), `$_POST` reste vide côté PHP : il faut alors lire le corps brut avec `php://input`. Regarder cet en-tête permet de le diagnostiquer en quelques secondes.
- **Limite.** POST ne chiffre rien : sans HTTPS, le corps reste lisible par quiconque capture le trafic. Nous le vérifierons avec Wireshark dans la partie 3.
**Comparaison GET / POST.**
 
| Critère | GET | POST |
| --- | --- | --- |
| Emplacement des données | Dans l'URL (`?nom=DOUZAN`) | Dans le corps de la requête |
| Visible dans la barre d'adresse | Oui | Non |
| Tableau PHP | `$_GET` | `$_POST` |
| Conservé dans l'historique et les favoris | Oui | Non |
| Usage typique | Recherches, filtres, pages à mettre en favori | Inscription, commande, suppression |
| Sûr sans HTTPS | Non | Non |
 
### 2.5 Étape 4 : une erreur 404
 
Nous avons chargé une page qui n'existe pas : `http://localhost/TP1_ArchWeb/absent.php`. Nous avons relevé le code de statut dans l'onglet Réseau et le contenu affiché par la page.
 
| Élément relevé | Valeur observée |
| --- | --- |
| Méthode | `GET` |
| URL demandée | `http://localhost/TP1_ArchWeb/absent.php` |
| Code de statut | `404` |
| Message du statut | `Not Found` |
| Contenu affiché par la page | `Not Found - The requested URL was not found on this server.` |
| `Content-Type` de la réponse | `text/html; charset=iso-8859-1` |
| `Content-Length` de la réponse | `295` |
 
![Capture 9 : requête absent.php avec le code 404 et page d'erreur](captures/capture-09-erreur-404.png)
 
*Figure 9 : la requête `absent.php` dans l'onglet Réseau et la page d'erreur affichée, avec le code de statut 404.*
 
**Analyse.**
 
- **Lecture du code.** Le code `404` signifie que le serveur fonctionne et a bien reçu la requête, mais qu'il ne trouve aucune ressource à l'adresse demandée. Le problème ne vient donc ni du réseau ni du serveur lui-même, mais du chemin demandé.
- **Le code prime sur l'affichage.** La page affiche un message lisible (« Not Found - The requested URL was not found on this server. »), mais c'est le code de statut qui fait foi : un site peut afficher une jolie page d'erreur tout en renvoyant un `200`, ou l'inverse. Le client (navigateur, script, API) s'appuie sur le code, pas sur le texte.
- **Une vraie réponse HTTP.** Même une erreur est une réponse complète, avec ses en-têtes : le serveur a renvoyé un contenu de `295` octets, de type `text/html; charset=iso-8859-1`.
- **Une page générée par Apache.** Ce contenu n'a pas été produit par notre code PHP, puisque le fichier `absent.php` n'existe pas. Le jeu de caractères `iso-8859-1` le confirme : il diffère de l'`UTF-8` utilisé par `formulaire.php`, car il s'agit de la page d'erreur par défaut d'Apache.
- **Causes fréquentes d'un 404.** Une faute de frappe dans le chemin, un fichier absent ou mal placé, une casse incorrecte sous Linux, ou une règle de réécriture d'URL mal écrite.
- **Différence avec un 500.** Un `500` indique une erreur dans le code côté serveur (par exemple une erreur PHP) : il faut alors consulter le journal d'erreurs PHP. Savoir distinguer les deux évite de chercher au mauvais endroit.
- **Importance pour une API.** Le client JavaScript s'appuie sur les codes pour savoir si une opération a réussi (famille 2xx), si la ressource est introuvable (404) ou si le serveur a échoué (5xx).
### 2.6 Étape 5 : une redirection
 
Nous avons chargé `http://localhost/TP1_ArchWeb/redirige.php`. Deux requêtes sont apparues dans l'onglet Réseau (l'option « Conserver les journaux » étant cochée, la première n'a pas été effacée par le changement de page).
 
| Élément relevé | Requête 1 | Requête 2 |
| --- | --- | --- |
| Méthode | `GET` | `GET` |
| URL | `http://localhost/TP1_ArchWeb/redirige.php` | `http://localhost/TP1_ArchWeb/formulaire.php` |
| Code de statut | `302` | `200` |
| Message du statut | `Found` | `OK` |
| En-tête `Location` | `formulaire.php` | (absent) |
| `Content-Length` de la réponse | `0` | `387` |
 
![Capture 10 : première requête de la redirection](captures/capture-10-redirection-liste.png)
 
*Figure 10 : première requête de la redirection (`redirige.php`) dans l'onglet Réseau, avec le code 302 et l'en-tête `Location`.*
 
![Capture 11 : seconde requête de la redirection](captures/capture-11-Requete-2.png)
 
*Figure 11 : seconde requête de la redirection (`formulaire.php`), avec le code 200.*
 
**Analyse.**
 
- **Première requête.** Le serveur a répondu à `redirige.php` par un code `302` (`Found`) accompagné de l'en-tête `Location: formulaire.php`. Ce code ne renvoie pas de page : il signifie « la ressource se trouve ailleurs, va voir à cette adresse ». Il provient de la ligne `header('Location: formulaire.php');` de notre script, PHP utilisant le code 302 par défaut.
- **Réponse vide.** La réponse à la première requête n'a pas de corps (`Content-Length` : `0`), car le script s'arrête aussitôt avec `exit`. Seuls comptent ici le code et l'en-tête.
- **Rôle du navigateur.** C'est le navigateur qui suit la redirection, **automatiquement et sans action de notre part** : il lit l'en-tête `Location`, puis envoie une seconde requête `GET` vers `http://localhost/TP1_ArchWeb/formulaire.php`. Le chemin relatif `formulaire.php` est complété à partir de l'URL de la première requête. Cette seconde requête reçoit la vraie page, avec un code `200` (`OK`) et un `Content-Length` de `387` octets, identique à celui relevé à l'étape 1 : c'est bien la même page.
- **Ce que l'on voit sans l'outil.** Une redirection correspond à **deux allers-retours** entre le navigateur et le serveur. Sans l'onglet Réseau, on ne voit que la page finale, et l'URL de la barre d'adresse a simplement changé de `redirige.php` à `formulaire.php`.
- **Usages courants.** Après une connexion, après l'envoi d'un formulaire (motif Post/Redirect/Get, qui évite le renvoi accidentel d'un formulaire en rechargeant la page), ou pour passer de HTTP à HTTPS.
- **Pannes typiques.**
  - Une **boucle de redirection** (message « trop de redirections »), repérable à la chaîne de 301/302 dans l'onglet Réseau.
  - Des **données de formulaire perdues**, car la seconde requête est un nouveau `GET`.
  - L'erreur PHP *headers already sent*, qui apparaît quand `header()` est appelé après qu'un affichage a déjà commencé : les en-têtes doivent être envoyés avant tout contenu.
### 2.7 Étape 6 : le cache (code 304)
 
Nous avons décoché l'option « Désactiver le cache », puis rechargé deux fois de suite une page statique : `http://localhost/ExerciceCours/` (un fichier HTML sans PHP). Nous avons comparé les deux requêtes obtenues, puis recoché la case.
 
| Élément relevé | Premier chargement | Second chargement |
| --- | --- | --- |
| Méthode | `GET` | `GET` |
| URL | `http://localhost/ExerciceCours/` | `http://localhost/ExerciceCours/` |
| Code de statut | `200` (`OK`) | `304` (`Not Modified`) |
| Taille indiquée | `549` octets | `549` octets (copie en cache) |
| Volume transféré | `857` octets | `822` octets |
| `Content-Length` (réponse) | `549` | (absent) |
| `Content-Type` (réponse) | `text/html` | (absent) |
| `ETag` (réponse) | `"225-65abb92b73b53"` | `"225-65abb92b73b53"` |
| `Last-Modified` (réponse) | `Sat, 05 Sep 2026 12:32:07 GMT` | `Sat, 05 Sep 2026 12:32:07 GMT` |
| `If-None-Match` (requête) | (absent) | `"225-65abb92b73b53"` |
| `If-Modified-Since` (requête) | (absent) | `Sat, 05 Sep 2026 12:32:07 GMT` |
 
 
![Capture 12 : premier chargement, code 200](captures/capture-12-cache-200.png)
 
*Figure 12 : premier chargement de la page statique, avec le code 200 et les en-têtes `ETag` et `Last-Modified`.*
 
![Capture 13 : second chargement, code 304](captures/capture-13-cache-304.png)
 
*Figure 13 : second chargement de la même page, avec le code 304 et les en-têtes de requête `If-None-Match` / `If-Modified-Since`.*
 
**Analyse.**
 
- **Premier chargement.** Le serveur renvoie la page complète avec un code `200`. Sa réponse contient deux en-têtes qui identifient la version de la ressource : `Last-Modified` (date de dernière modification du fichier, ici le 5 septembre 2026) et `ETag` (empreinte de cette version, ici `"225-65abb92b73b53"`). Le navigateur garde une copie de la page avec ces deux valeurs.
- **Second chargement.** Le navigateur ne redemande pas la page à l'aveugle : il envoie une **requête conditionnelle**, avec les en-têtes `If-None-Match` (valeur de l'`ETag` mémorisé) et `If-Modified-Since` (valeur de `Last-Modified`). Il demande en substance : « as-tu une version plus récente que celle-ci ? ».
- **Réponse du serveur.** Comme le fichier n'a pas changé, Apache répond `304 Not Modified` : il confirme que la copie du navigateur est toujours valable et **n'envoie pas le contenu**. On le voit à l'absence des en-têtes `Content-Length` et `Content-Type` dans cette réponse. La taille de `549` octets affichée correspond à la copie réutilisée depuis le cache, et non à un nouveau téléchargement.
- **Gain obtenu.** Le serveur n'a pas à renvoyer la page, ce qui économise de la bande passante et soulage le serveur. Sur un vrai site avec des images, scripts et feuilles de style lourds, l'économie est considérable.
- **Un cache n'est pas toujours interrogé.** Selon la façon de recharger la page, le navigateur peut ne pas contacter le serveur du tout et servir directement sa copie. La requête conditionnelle observée ici est le mécanisme de **validation** du cache.
- **Piège fréquent.** C'est la cause du problème classique « nous avons modifié notre CSS, mais rien ne change » : le navigateur affiche encore l'ancienne copie en cache. Le réflexe consiste à vérifier ici si le fichier est servi depuis le cache, à recharger avec Ctrl+F5 (qui force une requête complète) et, en production, à changer le nom du fichier (par exemple `style.css?v=2`) pour forcer le téléchargement.
- **Remarque sur l'adresse.** L'onglet Réseau indique l'adresse `[::1]:80` : le navigateur a joint le serveur via l'adresse de bouclage IPv6 (`::1`) et non `127.0.0.1`. Nous en tiendrons compte lors de l'analyse avec Wireshark.
### 2.8 Étape 7 : un vrai site
 
Nous avons chargé le site `https://esatic.ci` (avec l'option « Désactiver le cache » cochée), puis affiché la colonne **Protocole** de l'onglet Réseau (clic droit sur l'en-tête des colonnes). Nous avons relevé les mesures indiquées en bas de l'outil.
 
| Mesure | Valeur observée |
| --- | --- |
| Site testé | `https://esatic.ci` |
| Nombre de requêtes | `183` |
| Volume transféré | `6,44 Mo` |
| Taille totale des ressources (non compressées) | `16,04 Mo` |
| Temps de chargement complet (`load`) | `31,15 s` |
| Versions de HTTP rencontrées | `HTTP/2` et `HTTP/3` (le serveur local `localhost`, lui, utilise `HTTP/1.1`) |
 
Exemples de ressources observées :
 
| Type de ressource | Exemple (nom ou domaine) | Protocole | Taille transférée |
| --- | --- | --- | --- |
| Document HTML principal | `esatic.ci` (`/`) | `HTTP/2` | `17,04 ko` (taille réelle : `207,33 ko`) |
| Image | `esatic_chiffre.jpg` | `HTTP/2` | `126,46 ko` |
| Script JavaScript | `counter.min.js?ver=4.4.1` | `HTTP/2` | `126,72 ko` |
| Ressource d'un domaine tiers (police) | `fonts.gstatic.com` (fichier `.woff2`) | `HTTP/3` | `23,26 ko` |
 
![Capture 14 : liste des requêtes avec la colonne Protocole](captures/capture-14-vrai-site-protocole.png)
 
*Figure 14 : onglet Réseau après le chargement de `esatic.ci`, avec la colonne Protocole affichée et le bilan en bas de l'outil.*
 
**Analyse.**
 
- **Une page, de nombreuses requêtes.** Alors que `formulaire.php` ne demandait qu'une seule requête, l'affichage de `esatic.ci` en a généré `183`. Une page réelle charge des dizaines, voire des centaines de ressources : images, feuilles de style, scripts, polices, outils externes.
- **Un coût mesurable.** Le chargement complet a transféré `6,44 Mo` et a pris `31,15 s` jusqu'à l'événement `load`. Ces chiffres montrent ce que coûte réellement l'affichage d'un site, en bande passante comme en temps. Pour comparaison, notre page locale pesait `387` octets et se chargeait en `4 ms`.
- **Effet de la compression.** Le volume transféré (`6,44 Mo`) est nettement inférieur à la taille réelle des ressources (`16,04 Mo`). Le document HTML principal illustre l'écart : `17,04 ko` transférés pour `207,33 ko` une fois décompressé, soit une réduction d'environ 92 %. Le navigateur annonce en effet les formats qu'il sait décompresser (en-tête de requête `Accept-Encoding: gzip, deflate, br, zstd`) et le serveur compresse les réponses en conséquence.
- **Des ressources de domaines différents.** Une partie des requêtes ne vise pas le site lui-même mais des domaines tiers, comme `fonts.gstatic.com` pour les polices. Chacune dépend d'un autre serveur et peut ralentir l'affichage.
- **Versions de HTTP.** Le site esatic.ci utilise `HTTP/2` pour ses propres ressources et `HTTP/3` pour certaines ressources externes, tandis que notre serveur local parle `HTTP/1.1`. HTTP/2 et HTTP/3 permettent d'envoyer plusieurs ressources en parallèle sur une seule connexion, contrairement à HTTP/1.1 où les ressources sont servies plus en séquence.
- **Un site en HTTPS.** Contrairement à `localhost`, ce site est servi en `https`. Le navigateur nous montre le contenu des échanges, mais Wireshark ne pourra pas le lire : nous le vérifierons à l'étape 9 de la partie 3.
- **Intérêt pour la performance.** C'est le point de départ de tout travail d'optimisation : repérer l'image trop lourde, le script qui bloque l'affichage, la requête qui échoue en silence (code 4xx ou 5xx). Dans notre cas, la ressource la plus lourde est `/wp-content/plugins/wp-google-map-plugin/assets/js/maps.js` (`1,85 Mo`) et la plus lente `/wp-content/uploads/2026/07/esatic_chriffre.jpg` (`13,72 s`).
## 3. Partie 2 : Installer Wireshark
 
### 3.1 Rôle de Wireshark et règle d'usage
 
Wireshark capture les paquets qui passent par une carte réseau et les décode. Le navigateur, lui, ne montre que ses propres requêtes, déjà décodées ; Wireshark voit **tout** ce qui circule sur l'interface, quel que soit le programme, et descend sous HTTP : adresses IP, ports, connexions TCP, DNS.
 
**Règle d'usage :** nous ne capturons que sur notre propre machine ou sur un réseau où nous y sommes autorisés. Capturer le trafic d'autres personnes sans autorisation est illégal.
 
### 3.2 Installation
 
Nous avons installé Wireshark sous Windows, à partir de l'installateur téléchargé sur le site officiel `wireshark.org`.
 
| Élément | Valeur |
| --- | --- |
| Système d'exploitation | `Windows 11 64 bits (26H2), build 26300` |
| Version de Wireshark | `4.6.10 (v4.6.10-0-geac916f07299)` |
| Version de Npcap | `1.89` (bibliothèque de capture `libpcap 1.10.7`) |
| Option *Support loopback traffic* | `cochée` |
 
Au cours de l'installation :
 
- nous avons laissé **Npcap** coché : c'est la bibliothèque qui permet à Wireshark de capturer les paquets sous Windows ;
- dans l'installateur de Npcap, nous avons coché **Support loopback traffic**. Cette option est indispensable : sans elle, les échanges avec `localhost` ne sont pas capturés. Sa présence est confirmée par l'interface **Adapter for loopback traffic capture** dans la liste des interfaces de Wireshark.
Les informations de version ont été relevées dans le menu **Aide > À propos de Wireshark**. Cette version intègre les bibliothèques `nghttp2` et `nghttp3`, qui lui permettent de décoder les échanges HTTP/2 et HTTP/3 que nous avons rencontrés à l'étape 7 de la partie 1.


## 4. Partie 3 : Capturer et analyser avec Wireshark

### 4.1 Étape 1 : choisir l'interface

Au lancement de Wireshark, la page d'accueil liste les interfaces, chacune accompagnée d'une petite courbe d'activité. Nous avons choisi l'interface de la boucle locale : **Adapter for loopback traffic capture**.

Dans le champ *filtre de capture*, au-dessus de la liste, nous avons saisi `tcp port 80`. Ce filtre ne conserve que le trafic TCP du port 80, c'est-à-dire le trafic web en clair (HTTP).

| Élément | Valeur |
| --- | --- |
| Interface sélectionnée | `Adapter for loopback traffic capture` |
| Filtre de capture | `tcp port 80` |

![Capture 16 : interface loopback et filtre de capture](captures/capture-16-wireshark-interface-filtre.png)

*Figure 16 : interface « Adapter for loopback traffic capture » sélectionnée, avec le filtre de capture `tcp port 80` saisi.*

**Justification.**

- Une machine possède plusieurs interfaces (Wi-Fi, Ethernet, boucle locale). Les échanges avec `localhost` ne sortent jamais sur le Wi-Fi ni sur l'Ethernet : ils passent uniquement par la boucle locale. Capturer sur une autre interface n'aurait rien montré.
- L'erreur la plus fréquente avec Wireshark est de capturer sur la mauvaise interface et de ne rien voir. Le choix dépend de l'emplacement du serveur : en local, la boucle ; vers Internet, l'interface réseau principale.
- Le filtre de capture limite **ce qui est enregistré** au trafic web. Sur un serveur très actif, il évite de remplir le disque en quelques minutes.

### 4.2 Étape 2 : lancer une capture

Nous avons double-cliqué sur l'interface pour démarrer la capture. Dans le navigateur, nous avons rechargé `http://localhost/TP1_ArchWeb/formulaire.php` avec **Ctrl+F5**. Nous sommes ensuite revenus dans Wireshark et avons cliqué sur le **carré rouge** pour arrêter la capture.

| Élément | Valeur |
| --- | --- |
| Nombre de paquets capturés | `15` (à vérifier dans la barre d'état) |
| Durée approximative de la capture | `5,1 s` (à vérifier : colonne *Time* du dernier paquet) |

![Capture 17 : capture arrêtée](captures/capture-17-wireshark-capture-arretee.png)

*Figure 17 : capture arrêtée après le rechargement de `formulaire.php`, avec la liste des paquets enregistrés.*

**Analyse.**

- **Méthode.** Nous avons lancé la capture, provoqué l'action, puis arrêté : la capture ne contient que ce qui nous intéresse. C'est la bonne méthode de débogage : une capture **courte et ciblée** autour du moment où le problème se produit, car une capture de dix minutes contient des milliers de paquets inutiles.
- **Rôle du Ctrl+F5.** Il force le navigateur à envoyer une vraie requête au lieu de réutiliser sa copie en cache (étape 6 de la partie 1).
- **Constat.** La capture contient `15` paquets pour un simple rechargement : bien plus que la requête et la réponse HTTP, car chaque échange s'accompagne de paquets de gestion de la connexion TCP (ouverture, acquittements, fermeture). Nous les détaillerons à l'étape 5.

### 4.3 Étape 3 : filtrer avec un filtre d'affichage

Dans la barre *filtre d'affichage*, nous avons saisi `http` et validé. La barre est passée au vert.

| Élément | Valeur |
| --- | --- |
| Filtre d'affichage | `http` |
| Nombre de lignes affichées | `4` |
| Ligne de la requête | `GET /TP1_ArchWeb/formulaire.php HTTP/1.1` (paquet n° 4) |
| Ligne de la réponse | `HTTP/1.1 200 OK (text/html)` (paquet n° 6) |
| Requête de l'icône | `GET /favicon.ico HTTP/1.1` (paquet n° 8) |
| Réponse à l'icône | `HTTP/1.1 200 OK (text/html)` (paquet n° 10) |

![Capture 18 : filtre d'affichage http](captures/capture-18-wireshark-filtre-http.png)

*Figure 18 : liste des paquets avec le filtre d'affichage `http` (barre verte), montrant les requêtes et les réponses.*

**Analyse.**

- **Principe.** Le filtre d'affichage **n'efface rien** : il masque ce qui ne correspond pas. Nous pouvons le changer autant de fois que nécessaire sans refaire la capture.
- **Résultat.** Il ne reste que les messages HTTP. Outre la page demandée (requête n° 4, réponse n° 6), le navigateur a demandé de lui-même l'icône `favicon.ico` du site (n° 8 et 10) : c'est une requête que nous n'avions pas déclenchée volontairement, et que seul un outil de capture rend visible. Les paquets de gestion de TCP, masqués ici, réapparaîtront à l'étape 5.
- **Différence avec le filtre de capture.** Le filtre de capture (`tcp port 80`, étape 1) choisit **ce qui est enregistré** et ne se modifie plus après coup. Le filtre d'affichage (`http`) choisit **ce qui est montré** et se change à tout moment.
- **Utilité.** Savoir filtrer permet de retrouver la requête qui échoue (`http.response.code >= 400`) ou le trafic d'une seule machine.

### 4.4 Étape 4 : lire les couches

Nous avons cliqué sur la ligne de la requête (paquet n° 4). Le panneau du milieu détaille le paquet, avec une ligne par couche. Nous avons déplié chaque ligne et complété le tableau.

| Couche (cours, ch. 1.4) | Ligne dans Wireshark | Information à relever |
| --- | --- | --- |
| Accès réseau | *Null/Loopback* | Type de trame : boucle locale (*Null/Loopback*), famille `IPv6 (…)`, sans adresse MAC |
| Internet | *Internet Protocol Version 6* | Adresse source : `::1` ; adresse destination : `::1` |
| Transport | *Transmission Control Protocol* | Port source : `51804` ; port destination : `80` |
| Application | *Hypertext Transfer Protocol* | Méthode : `GET` ; chemin : `/TP1_ArchWeb/formulaire.php` ; en-têtes : `Host: localhost`, `User-Agent`, `Accept`, `Accept-Language`, `Accept-Encoding`, `Connection: keep-alive`, `Cookie`, `Cache-Control: no-cache`, `Pragma: no-cache` |

![Capture 19a : trame, boucle locale, IPv6 et TCP](captures/capture-19a-wireshark-couches-1.png)

*Figure 19a : paquet n° 4 (requête GET) sélectionné, avec les couches Frame, Null/Loopback, Internet Protocol Version 6 et Transmission Control Protocol dépliées dans le panneau du milieu.*

![Capture 19b : couche HTTP et octets](captures/capture-19b-wireshark-couches-2.png)

*Figure 19b : suite du même paquet, avec la couche Hypertext Transfer Protocol dépliée (ligne de requête, en-têtes) et les octets correspondants surlignés dans le panneau hexadécimal.*

**Analyse.**

- **Modèle en couches.** Chaque couche ajoute son en-tête autour de celle du dessus (encapsulation) : le message HTTP est placé dans un segment TCP, lui-même placé dans un paquet IPv6, lui-même placé dans une trame de la boucle locale. Les tailles le confirment : `713` octets de données HTTP, plus `20` octets d'en-tête TCP, donnent les `733` octets de charge utile IPv6 ; avec l'en-tête IPv6 (`40` octets) et celui de la boucle locale (`4` octets), on retrouve les `777` octets de la trame.
- **Adresses.** Les adresses source et destination sont toutes deux `::1`, l'adresse de bouclage IPv6 : le client et le serveur sont sur la même machine. Cela correspond à l'adresse `[::1]:80` vue dans l'onglet Réseau du navigateur (étape 6 de la partie 1). Il n'y a pas d'adresse MAC, car le paquet ne quitte jamais l'ordinateur.
- **Ports.** Le port de destination `80` est celui d'Apache (HTTP). Le port source `51804` est un port temporaire choisi par Firefox pour cette connexion.
- **Drapeaux TCP.** Le paquet porte `PSH, ACK` : il transmet immédiatement des données (`PSH`) tout en acquittant les octets déjà reçus (`ACK`). Il s'agit de la requête HTTP elle-même, envoyée après la poignée de main que nous détaillerons à l'étape 5.
- **Requête HTTP.** Les en-têtes sont ceux que le navigateur affichait dans la partie 1. Les en-têtes `Cache-Control: no-cache` et `Pragma: no-cache` sont ajoutés par le rechargement forcé **Ctrl+F5**, qui demande au serveur de ne pas répondre depuis un cache.
- **Lien avec les octets.** Le panneau du bas montre les mêmes octets en hexadécimal : en cliquant sur un en-tête HTTP, les octets correspondants sont surlignés. Wireshark ne fait que décoder ce qui circule réellement.
- **Méthode de diagnostic.** Quand « ça ne marche pas », on cherche la couche en cause **du bas vers le haut** : une mauvaise adresse IP signifie que le client parle au mauvais serveur ; un mauvais port (par exemple Apache sur 8080 alors que l'on appelle le 80) bloque la connexion ; si l'IP et le port sont corrects, le problème est dans HTTP, donc dans l'application. Cette démarche évite de modifier son code au hasard.

### 4.5 Étape 5 : la connexion TCP

Nous avons remplacé le filtre d'affichage par `tcp.port == 80`. La capture contient `15` paquets, tous liés à une **seule connexion TCP** entre le navigateur (port `51804`) et Apache (port `80`).

**Poignée de main (*three-way handshake*).** Avant la requête HTTP, nous avons repéré trois paquets :

| N° du paquet | Indicateur (*flags*) | Sens | Rôle |
| --- | --- | --- | --- |
| `1` | `[SYN]` | client (`51804`) → serveur (`80`) | Le client demande l'ouverture de la connexion |
| `2` | `[SYN, ACK]` | serveur (`80`) → client (`51804`) | Le serveur accepte et acquitte |
| `3` | `[ACK]` | client → serveur | Le client confirme : la connexion est établie |

**Déroulement complet de la capture.**

| N° | Contenu | Rôle |
| --- | --- | --- |
| 1 à 3 | `[SYN]`, `[SYN, ACK]`, `[ACK]` | Ouverture de la connexion |
| 4 | `GET /TP1_ArchWeb/formulaire.php HTTP/1.1` | Requête de la page |
| 5 | `[ACK]` (`Ack=714`) | Le serveur confirme la réception de la requête |
| 6 | `HTTP/1.1 200 OK (text/html)` | Réponse : la page HTML |
| 7 | `[ACK]` (`Ack=643`) | Le client confirme la réception de la page |
| 8 et 9 | `GET /favicon.ico HTTP/1.1`, `[ACK]` | Requête automatique de l'icône du site |
| 10 et 11 | `HTTP/1.1 200 OK (image/x-icon)`, `[ACK]` | Réponse : l'icône (environ `31` ko) |
| 12 et 13 | `[FIN, ACK]` (serveur), `[ACK]` (client) | Le serveur ferme sa moitié de la connexion |
| 14 et 15 | `[FIN, ACK]` (client), `[ACK]` (serveur) | Le client ferme la sienne |

![Capture 20 : poignée de main TCP](captures/capture-20-wireshark-handshake.png)

*Figure 20 : paquets de la connexion avec le filtre `tcp.port == 80`, dont `[SYN]`, `[SYN, ACK]` et `[ACK]` (n° 1 à 3).*

**Schéma du dialogue client-serveur.**

```
   Client (Firefox, port 51804)            Serveur (Apache, port 80)
          |  ------------ [SYN] ------------>  |   n° 1
          |  <--------- [SYN, ACK] ----------  |   n° 2
          |  ------------ [ACK] ------------>  |   n° 3
          |                                    |
          |  ---- GET /formulaire.php ------>  |   n° 4
          |  <---------- [ACK] --------------  |   n° 5
          |  <----- 200 OK (page HTML) ------  |   n° 6
          |  ------------ [ACK] ------------>  |   n° 7
          |                                    |
          |  ------ GET /favicon.ico ------->  |   n° 8
          |  <---------- [ACK] --------------  |   n° 9
          |  <----- 200 OK (icône) ----------  |   n° 10
          |  ------------ [ACK] ------------>  |   n° 11
          |                                    |
          |        (environ 5 secondes)        |
          |                                    |
          |  <-------- [FIN, ACK] -----------  |   n° 12
          |  ------------ [ACK] ------------>  |   n° 13
          |  ------- [FIN, ACK] ------------>  |   n° 14
          |  <---------- [ACK] --------------  |   n° 15
```

**Analyse.**

- **HTTP repose sur TCP.** Avant tout échange HTTP, le client et le serveur ouvrent une connexion TCP en trois messages. Le premier échange HTTP (paquet n° 4) ne commence qu'après la poignée de main.
- **Les acquittements.** Chaque envoi de données est confirmé par un `[ACK]` de l'autre côté. Le `Ack=714` du paquet n° 5 signifie que le serveur a bien reçu les `713` octets de la requête et attend l'octet suivant.
- **Une seule poignée de main pour deux ressources.** La page et l'icône ont été demandées sur la **même connexion** : il n'y a qu'une ouverture (n° 1 à 3) pour deux requêtes HTTP. C'est l'intérêt du *keep-alive* (`Connection: Keep-Alive`, vu à l'étape 6 de la partie 1) : garder la connexion ouverte évite de refaire la poignée de main pour chaque image ou script.
- **Fermeture différée.** Les paquets `[FIN, ACK]` n'arrivent qu'environ `5` secondes après la réponse (n° 12 à 15). Cela correspond à la valeur `Keep-Alive: timeout=5` envoyée par Apache dans ses réponses : le serveur ferme la connexion après cinq secondes d'inactivité. La fermeture suit elle-même un échange en quatre paquets, chaque côté fermant sa moitié de la connexion.
- **Diagnostic.** La poignée de main est un diagnostic très fiable : un `[SYN]` sans réponse indique un serveur arrêté ou un pare-feu qui bloque ; un `[RST]` en réponse indique que rien n'écoute sur ce port (Apache non démarré) ; le temps entre `[SYN]` et `[SYN, ACK]` mesure la latence du réseau (ici : `0.070500` ms, à lire dans la colonne *Time*).

### 4.6 Étape 6 : suivre le flux TCP

Par un clic droit sur la requête HTTP (paquet n° 4), puis **Suivre > Flux TCP**, nous avons affiché l'intégralité de l'échange sous forme de texte : la requête en rouge, la réponse en bleu.

![Capture 21 : flux TCP suivi](captures/capture-21-wireshark-flux-tcp.png)

*Figure 21 : fenêtre « Suivre le flux TCP » montrant la requête `GET /TP1_ArchWeb/formulaire.php` (rouge) et la réponse du serveur (bleu).*

**Contenu du flux.** Le flux contient deux échanges successifs, sur la même connexion TCP :

1. `GET /TP1_ArchWeb/formulaire.php HTTP/1.1`, suivi de la réponse `HTTP/1.1 200 OK` contenant le code HTML de la page (`387` octets) ;
2. `GET /favicon.ico HTTP/1.1`, suivi de la réponse `HTTP/1.1 200 OK` contenant l'icône du site (`30894` octets, type `image/x-icon`). Le contenu de cette réponse est binaire : le flux l'affiche comme une suite de caractères illisibles, ce qui est normal pour une image.

**Comparaison avec l'onglet Réseau du navigateur (partie 1).**

| Élément | Navigateur (partie 1) | Wireshark (flux TCP) |
| --- | --- | --- |
| Ligne de requête | `GET /TP1_ArchWeb/formulaire.php` | `GET /TP1_ArchWeb/formulaire.php HTTP/1.1` |
| `Host` | `localhost` | `localhost` |
| `User-Agent` | `Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:160.0) Gecko/20100101 Firefox/160.0` | identique |
| Statut | `200` | `HTTP/1.1 200 OK` |
| `Content-Type` | `text/html; charset=UTF-8` | `text/html; charset=UTF-8` |
| `Content-Length` | `387` | `387` |
| `Server` | `Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12` | identique |
| Contenu de la réponse | page HTML | le code HTML de `formulaire.php` (titre « Bonjour » avec un nom vide, deux formulaires) |

**Analyse.**

- **Mêmes informations, autre présentation.** Les valeurs relevées dans le navigateur se retrouvent à l'identique dans le flux TCP. Wireshark ne les met pas en forme : il montre la conversation complète, octet par octet, telle qu'elle a circulé sur le réseau, avec la ligne de requête, les en-têtes, une ligne vide, puis le corps.
- **Structure d'un message HTTP.** Chaque message est composé d'une ligne de départ (requête ou statut), d'en-têtes (un par ligne), d'une **ligne vide** qui les sépare du corps, puis du corps lui-même. Le flux le montre : le code HTML de la page commence après la ligne vide qui suit `Content-Type`.
- **Effet du Ctrl+F5.** La requête contient les en-têtes `Pragma: no-cache` et `Cache-Control: no-cache`, et aucun `If-None-Match` ni `If-Modified-Since` (contrairement au `304` de l'étape 6 de la partie 1) : le navigateur demande au serveur une réponse complète. Le titre affiche « Bonjour » sans nom, car aucun paramètre n'est transmis.
- **Un en-tête de plus que dans le navigateur.** La réponse contient `X-Powered-By: PHP/8.5.12`, en plus de `Server`. Ces deux en-têtes révèlent les versions des logiciels du serveur : on les masque en production (`ServerTokens Prod`, `expose_php = Off`).
- **Keep-alive visible.** Les deux réponses portent `Connection: Keep-Alive` et `Keep-Alive: timeout=5, max=100` puis `max=99` : le serveur annonce qu'il accepte `100` requêtes sur la connexion et la ferme après `5` secondes d'inactivité, ce qui explique les paquets `[FIN, ACK]` observés environ cinq secondes plus tard (étape 5).
- **Icône du site.** Le navigateur a demandé `/favicon.ico` de lui-même, avec l'en-tête `Referer: http://localhost/TP1_ArchWeb/formulaire.php` qui indique la page d'origine. La réponse indique `Last-Modified` et `ETag` : cette ressource pourra donc être mise en cache.
- **Utilité de cette vue.** Elle révèle des défauts invisibles ailleurs : un espace ou une ligne vide avant `<?php` (cause de l'erreur *headers already sent*), un caractère invisible en début de fichier, un message d'erreur PHP glissé au milieu d'une réponse JSON qui la rend illisible pour le JavaScript, ou un mauvais encodage des accents. Ici, la page est propre : le corps commence directement par `<!DOCTYPE html>`.

### 4.7 Étape 7 : voir un formulaire passer

Nous avons relancé une capture sur la boucle locale, avec le filtre de capture `tcp port 80` saisi **avant** le démarrage. Nous avons envoyé le nom `DOUZAN` avec le **second formulaire** (POST) de `formulaire.php`, puis arrêté la capture (`11` paquets). Nous avons appliqué le filtre d'affichage :

`http.request.method == "POST"`

| Élément | Valeur |
| --- | --- |
| Filtre d'affichage | `http.request.method == "POST"` |
| Numéro du paquet | `4` |
| Taille de la trame | `901` octets |
| Port source → port destination | `56451` → `80` |
| Ligne de requête | `POST /TP1_ArchWeb/formulaire.php HTTP/1.1` |
| `Content-Type` | `application/x-www-form-urlencoded` |
| `Content-Length` | `10` |
| Section *HTML Form URL Encoded* | champ (`Key`) : `nom` ; valeur (`Value`) : `DOUZAN` |
| Donnée brute transmise | `nom=DOUZAN` |

![Capture 22 : requête POST avec le formulaire en clair](captures/capture-22-wireshark-post-clair.png)

*Figure 22 : paquet POST (n° 4) sélectionné, section « HTML Form URL Encoded » dépliée : le nom saisi est lisible en clair, tout comme les octets du corps dans le panneau hexadécimal.*

**Analyse.**

- **Contenu lisible.** En dépliant la section *HTML Form URL Encoded*, le nom saisi apparaît **en clair** : `nom = DOUZAN`. Le corps de la requête (`nom=DOUZAN`, `10` octets, comme l'indique `Content-Length`) circule sans aucune protection, et il est aussi lisible dans les octets bruts du panneau du bas.
- **Le même corps que dans le navigateur, vu du réseau.** Dans la partie 1, l'onglet Réseau nous montrait ce corps de requête depuis la page elle-même ; ici, Wireshark le lit **sur le réseau**. N'importe quel programme capable de capturer le trafic voit donc exactement les mêmes données.
- **Pas dans l'URL, mais pas protégé.** Contrairement à GET, la méthode POST n'expose pas la valeur dans l'URL (la ligne de requête ne contient que `/TP1_ArchWeb/formulaire.php`). Mais le corps voyage en texte clair : l'absence de la valeur dans l'URL ne protège rien contre une écoute du réseau.
- **Conséquence.** Un mot de passe envoyé de la même façon serait lisible par quiconque capture le trafic. Sur un Wi-Fi public, cette capture est à la portée de tous.
- **Rôle de HTTPS.** La confidentialité ne vient pas de la méthode (GET ou POST), mais du chiffrement : c'est la raison d'être de **HTTPS**, que nous observerons à l'étape 9.
- **Règle à retenir.** HTTPS partout, et jamais de mot de passe ni de donnée personnelle sur une page en HTTP. C'est aussi ainsi que l'on vérifie, lors d'un audit, qu'aucune donnée sensible ne circule en clair.

### 4.8 Étape 8 : la résolution DNS

Nous avons arrêté la capture précédente, puis lancé une nouvelle capture sur l'interface **Wi-Fi**, **sans filtre de capture**. Dans un terminal, nous avons exécuté `nslookup www.wikipedia.org`, puis arrêté la capture. Nous avons appliqué le filtre d'affichage :

`dns`

| Élément | Valeur |
| --- | --- |
| Interface de capture | `Wi-Fi` |
| Filtre de capture | aucun |
| Filtre d'affichage | `dns` |
| Paquets affichés | `23` sur `134` capturés (`17,2 %`) |
| Protocole de transport | `UDP` |
| Port source → port destination | `57016` → `53` |

![Capture 23 : liste des paquets DNS](captures/capture-23-wireshark-dns-liste.png)

*Figure 23 : paquets filtrés avec `dns`, avec les couples requête (`Standard query`) et réponse (`Standard query response`).*

**La requête.** Le paquet n° 85 est une requête DNS standard de type `A`.

| Élément | Valeur |
| --- | --- |
| Message | `Standard query 0x0002 A www.wikipedia.org.Home` |
| Source (notre PC) | `fe80::84cf:da04:1492:16bb` (MAC Intel `44:38:e8:70:5f:30`) |
| Destination (serveur DNS) | `fe80::1`, la box Orange (MAC ZTE `84:93:b2:00:dc:06`) |
| Taille de la trame | `102` octets (`816` bits) |

![Capture 24 : détail de la requête DNS](captures/capture-24-wireshark-dns-requete.png)

*Figure 24 : paquet n° 85, avec les couches Ethernet II, IPv6, UDP et DNS dépliées.*

**La réponse.** Pour `www.wikipedia.org`, le serveur renvoie les enregistrements suivants.

| Type | Contenu | Valeur |
| --- | --- | --- |
| `CNAME` | alias | `www.wikipedia.org` → `dyna.wikimedia.org` |
| `A` | adresse IPv4 | `185.15.59.224` |
| `AAAA` | adresse IPv6 | `2a02:ec80:300:ed1a::1` |

Durée de vie (`Time to live`) relevée dans la réponse : [à compléter : valeur lue dans la section Answers].

![Capture 25 : détail de la réponse DNS](captures/capture-25-wireshark-dns-reponse.png)

*Figure 25 : réponse DNS avec la section Answers dépliée (`CNAME` et `A`).*

**Le résultat de `nslookup`.**

![Capture 26 : résultat de nslookup](captures/capture-26-nslookup.png)

*Figure 26 : sortie de la commande `nslookup www.wikipedia.org`.*

**Comparaison entre `nslookup` et Wireshark.**

| Information | `nslookup` | Wireshark |
| --- | --- | --- |
| Serveur interrogé | `La_Fibre_Orange.Home` (`fe80::1`) | destination des requêtes : `fe80::1` |
| Nom canonique | `dyna.wikimedia.org` | enregistrement `CNAME` |
| Alias | `www.wikipedia.org` | nom demandé dans la requête |
| Adresse IPv4 | `185.15.59.224` | enregistrement `A` |
| Adresse IPv6 | `2a02:ec80:300:ed1a::1` | enregistrement `AAAA` |

**Analyse.**

- **Un échange en UDP sur le port 53.** Le PC envoie la question depuis un port éphémère (`57016`) vers le port standard du DNS (`53`). UDP suffit ici : une question, une réponse, sans poignée de main comme pour TCP à l'étape 5.
- **La box joue le rôle de serveur DNS.** Notre PC ne contacte pas directement un serveur de Wikipédia : il interroge la box (`fe80::1`), qui répond à sa place. C'est pourquoi `nslookup` indique « *Non-authoritative answer* » : la réponse ne vient pas du serveur qui gère le domaine, mais d'un intermédiaire.
- **Un alias, puis des adresses.** `www.wikipedia.org` n'est pas une machine : c'est un alias (`CNAME`) vers `dyna.wikimedia.org`, qui porte les adresses. `nslookup` le montre sur la ligne `Aliases`, Wireshark dans la section *Answers*.
- **Deux adresses pour un même nom.** `nslookup` affiche l'IPv6 et l'IPv4 car il pose deux questions : une de type `A` (IPv4) et une de type `AAAA` (IPv6). On les retrouve comme deux couples requête/réponse dans la capture.
- **Le suffixe `.Home`.** Windows ajoute d'abord le suffixe DNS du réseau de la box : la première requête porte sur `www.wikipedia.org.Home` (paquets n° 85 et 115). Elle est rejetée avec le code `Refused` (paquet n° 126). Windows envoie ensuite la vraie requête `www.wikipedia.org` (paquets n° 120 à 124), qui aboutit.

![Capture 27 : réponse Refused](captures/capture-27-wireshark-dns-refused.png)

*Figure 27 : paquet n° 126, réponse `Refused` à la requête sur `www.wikipedia.org.Home`.*

- **Les deux « timeout » de `nslookup`.** La sortie affiche deux fois `DNS request timed out` (`timeout was 2 seconds`) avant la réponse. [à compléter après vérification dans Wireshark : repérer les requêtes sans réponse ou répétées avec le même identifiant, environ 2 secondes d'écart]. Le résultat final reste correct, mais la commande a été ralentie d'environ 4 secondes.
- **Bruit de capture.** Sans filtre de capture, la liste contient aussi les requêtes du navigateur (par exemple `claude.ai`, paquets n° 96 à 106 : `160.79.104.10` en IPv4 et `2607:6bc0::10` en IPv6). Elles ne concernent pas `nslookup`, d'où l'intérêt d'un filtre d'affichage précis, par exemple `dns.qry.name contains "wikipedia"`.
- **Diagnostic.** Le DNS précède toute visite d'un site. Si la requête part sans réponse, la panne est côté serveur DNS ou réseau ; une réponse `Refused` ou `Name Error` (nom inexistant) indique un problème de nom ou de configuration. Dans ces cas, inutile de chercher dans le code PHP.
- **Confidentialité.** La requête voyage en clair : toute personne qui capture le trafic voit les noms de domaine consultés, même si le site est en HTTPS. C'est une limite à garder en tête pour l'étape 9.

### 4.9 Étape 9 : ce que change HTTPS

Nous avons relancé une capture sur l'interface principale (`[à compléter : nom de l'interface]`), **sans filtre de capture**, puis ouvert `https://fr.wikipedia.org` dans le navigateur avant d'arrêter la capture (`548` paquets). Nous avons appliqué le filtre d'affichage :

`tls`

Le filtre affiche `81` paquets sur `548` (`14,8 %`). La liste contient aussi les échanges d'autres applications ouvertes pendant la capture (par exemple `SNI=login.live.com` ou `SNI=main.vscode-cdn.net`). Nous nous sommes concentrés sur les paquets échangés avec `185.15.59.224`, l'adresse de Wikipédia déjà obtenue à l'étape 8.

**Le Client Hello.** C'est le premier message de la négociation TLS, envoyé par le navigateur. Nous l'avons repéré dans la liste, puis nous avons déplié *Transport Layer Security*.

| Élément | Valeur |
| --- | --- |
| Filtre d'affichage | `tls` |
| Numéro du paquet | `255` |
| Source → destination | `192.168.1.4` → `185.15.59.224` |
| Port source → port destination | `56623` → `443` (flux TCP n° 5) |
| Protocole | `TLSv1.3` |
| Taille de la trame | `2099` octets (`16792` bits) |
| Données TCP | `2045` octets |
| Longueur de l'enregistrement TLS | `2040` octets |
| Message | `Client Hello (SNI=fr.wikipedia.org)` |
| Nom du site (*server_name*) | `fr.wikipedia.org`, lisible en clair |

![Capture 28 : Client Hello avec le nom du site](captures/capture-28-wireshark-tls-client-hello.png)

*Figure 28 : paquet n° 255 (Client Hello) : le nom du site apparaît dans la colonne Info (`SNI=fr.wikipedia.org`) et en clair dans le panneau hexadécimal (`fr.wikipedia.org`).*

**Déroulement de la négociation.**

| N° | Sens | Message |
| --- | --- | --- |
| 255 | PC → serveur | `Client Hello (SNI=fr.wikipedia.org)` |
| 424 | serveur → PC | `Server Hello, Change Cipher Spec, Application Data, Application Data` |
| 425 | PC → serveur | `Change Cipher Spec, Application Data` |
| 426, 427 | PC → serveur | `Application Data` (`146` et `816` octets) |

**Les données applicatives.** Le paquet n° 426 appartient à la même connexion (flux n° 5) : il contient des données échangées après la négociation.

| Élément | Valeur |
| --- | --- |
| Numéro du paquet | `426` |
| Taille de la trame | `146` octets (`1168` bits) |
| Port source → port destination | `56623` → `443` |
| Données TCP | `92` octets |
| Type d'enregistrement TLS | `Application Data (23)` |
| Version affichée | `TLS 1.2 (0x0303)` |
| Longueur de l'enregistrement | `87` octets |
| Contenu | `Encrypted Application Data : 63c07f348fe48f9efba6aaa274fe422c…` (illisible) |

![Capture 29 : Application Data chiffrées](captures/capture-29-wireshark-tls-application-data.png)

*Figure 29 : paquet n° 426, dont le contenu (« Encrypted Application Data ») est illisible, tout comme les octets du panneau hexadécimal.*

**Comparaison avec HTTP (étapes 6 et 7).**

| Information | HTTP | HTTPS |
| --- | --- | --- |
| Adresse IP du serveur | visible | visible (`185.15.59.224`) |
| Nom du site | visible (en-tête `Host`) | visible (`SNI=fr.wikipedia.org`) |
| URL complète (chemin) | visible (`POST /TP1_ArchWeb/formulaire.php`) | chiffrée |
| En-têtes (`User-Agent`, cookies…) | visibles | chiffrés |
| Données de formulaire | `nom=DOUZAN` en clair | chiffrées |
| Contenu de la réponse | code HTML lisible | chiffré |
| Taille et moment des paquets | visibles | visibles |

**Analyse.**

- **Le nom du site reste visible.** Le nom est envoyé en clair dans le Client Hello (extension *Server Name Indication*), car le serveur en a besoin avant le début du chiffrement : une même adresse IP héberge souvent plusieurs sites, et le serveur doit savoir lequel présenter. Une personne qui capture le trafic sait donc **quel site** nous visitons. Elle ne sait ni quelle page, ni ce que nous y faisons.
- **Tout le reste est chiffré.** Après le `Server Hello`, tous les messages sont de type `Application Data` : en TLS 1.3, même la suite de la négociation (dont le certificat du serveur) est chiffrée. L'URL complète, les en-têtes et les données de formulaire ne sont plus lisibles : contrairement au `nom=DOUZAN` de l'étape 7, un mot de passe envoyé en HTTPS ne serait pas lisible dans la capture.
- **Une étiquette trompeuse.** Wireshark affiche « *Application Data Protocol: Hypertext Transfer Protocol* » dans le détail du paquet. Cela indique seulement le protocole transporté : le contenu reste inaccessible sans la clé de session.
- **Versions affichées.** Le Client Hello annonce `TLS 1.0 (0x0301)` et les paquets suivants `TLS 1.2 (0x0303)`, alors que la colonne *Protocol* indique `TLSv1.3`. Ce sont des valeurs historiques conservées pour la compatibilité avec les anciens équipements réseau : la version réellement utilisée est TLS 1.3.
- **Même la version de HTTP se négocie dans TLS.** Le panneau hexadécimal du Client Hello contient `h2` et `http/1.1` : le navigateur annonce les versions de HTTP qu'il sait parler (HTTP/2 en priorité). Ce choix se fait à l'intérieur de la négociation TLS, et non plus par une ligne `HTTP/1.1` lisible comme à l'étape 6.
- **Le nom fuit à plusieurs endroits.** Après le nom dans la requête DNS (étape 8), on le retrouve dans le Client Hello. Même les applications en arrière-plan se trahissent par leur SNI (`login.live.com`, `main.vscode-cdn.net`).
- **Des paquets QUIC.** Des paquets `QUIC` apparaissent avec le filtre `tls`, vers d'autres serveurs (`104.18.33.89`, `142.251.102.94`). C'est HTTP/3, qui fonctionne sur UDP et chiffre lui aussi son contenu. Pour Wikipédia, l'échange s'est fait en TLS sur TCP, ce qui explique les paquets `TLSv1.3` vers `185.15.59.224`.
- **Ce qu'HTTPS ne cache pas.** L'adresse IP du serveur, le nom du site, la taille et le rythme des paquets restent observables.
- **Anomalies sans rapport.** Les lignes noires (n° 280 et 287, `[TCP Previous segment not captured]`) sont des anomalies TCP signalées par Wireshark sur un autre serveur (`150.171.109.84`). Elles n'ont aucun lien avec le chiffrement.
- **En pratique.** Avec HTTPS, Wireshark ne permet plus de lire le contenu d'un échange : pour déboguer une requête, on utilise l'onglet Réseau du navigateur (partie 1), qui voit les données après déchiffrement. Wireshark reste utile pour diagnostiquer la négociation elle-même (serveur qui ne répond pas, message d'alerte TLS, certificat ou version refusés).
- **Règle à retenir.** HTTPS protège le contenu des échanges, pas le fait de les avoir : c'est pourquoi il est indispensable pour les mots de passe et les données personnelles, mais il ne rend pas la navigation anonyme.

### 4.10 Étape 10 : enregistrer la capture

Nous avons enregistré la capture avec **Fichier > Enregistrer sous**, au format `.pcapng`, sous le nom `captures/tp2-http.pcapng`.

| Élément | Valeur |
| --- | --- |
| Format | `.pcapng` |
| Fichier | `captures/tp2-http.pcapng` |
| Contenu | capture de l'étape 9 (`548` paquets) |

**Intérêt.** Une capture enregistrée peut être rouverte plus tard, jointe à un rapport de bug, envoyée à un collègue ou à l'hébergeur, ou comparée à une capture « avant » et « après » une correction. **Précaution.** Une capture peut contenir des mots de passe ou des cookies de session (en HTTP) et révèle les noms des sites contactés par toutes les applications : on ne la partage qu'avec prudence.

## 5. Partie 4 : versionner le travail

Le compte rendu, les pages de test et la capture sont versionnés avec Git :

​```bash
git add formulaire.php redirige.php captures/ compte-rendu-monitoring-httpd.md
git commit -m "TP : observation de HTTP (navigateur et Wireshark)"
git push
​```

Lien du dépôt : https://github.com/DrDragneel/Tp1WireShark

## 6. Réponses aux questions

**1. Pourquoi dit-on que HTTP est sans état ? Qu'est-ce qui permet malgré tout au serveur de reconnaître un visiteur ?**

HTTP est sans état car chaque requête est traitée indépendamment : le serveur ne garde pas en mémoire les requêtes précédentes du même client. Nos observations le montrent. À l'étape 5 de la partie 1, la seconde requête de la redirection est un nouveau `GET` qui ne transporte rien de la première. À l'étape 6, c'est le navigateur qui doit rappeler au serveur la version qu'il possède (`If-None-Match`, `If-Modified-Since`).

Ce qui permet de reconnaître un visiteur, ce sont les **cookies**. Le serveur envoie un en-tête `Set-Cookie` contenant un identifiant (par exemple `PHPSESSID` en PHP), le navigateur le renvoie dans l'en-tête `Cookie` de chaque requête suivante, et le serveur retrouve les données de session associées. Nous avons observé un en-tête `Cookie` dans la requête de l'étape 4 (figure 19b) : [à compléter : nom du cookie lu dans la figure]. Ces cookies voyagent en clair en HTTP : quiconque capture le trafic peut voler la session, d'où l'intérêt de HTTPS.

**2. Où se trouvent les données d'un formulaire envoyé en GET ? en POST ? L'une des deux est-elle sûre sans HTTPS ?**

En **GET**, les données sont dans l'URL (`?nom=DOUZAN`), sans corps de requête (figures 5 et 6). En **POST**, elles sont dans le corps, encodées en `application/x-www-form-urlencoded` (`nom=DOUZAN`, `10` octets) (figures 7 et 8). **Aucune des deux n'est sûre sans HTTPS** : la capture de l'étape 7 montre le corps du POST lisible en clair (figure 22), et l'URL du GET apparaît dans la ligne de requête. POST évite seulement de laisser les valeurs dans l'URL, l'historique et les journaux du serveur ; la confidentialité vient du chiffrement (figure 29).

**3. Que contient la réponse à une requête `HEAD` ?**

Nous avons exécuté `curl.exe -I http://localhost/TP1_ArchWeb/formulaire.php` :

```
HTTP/1.1 200 OK
Date: Tue, 01 Dec 2026 07:54:07 GMT
Server: Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.5.12
X-Powered-By: PHP/8.5.12
Content-Type: text/html; charset=UTF-8
```

![Capture 30 : requête HEAD avec curl](captures/capture-30-curl-head.png)

*Figure 30 : sortie de `curl.exe -I` sur `formulaire.php`.*

La réponse à une requête `HEAD` contient la **ligne de statut** (`HTTP/1.1 200 OK`) et les **en-têtes**, mais **aucun corps** : le code HTML de la page n'est pas renvoyé. Le serveur répond comme pour un `GET`, sans envoyer le contenu.

Nous remarquons que :

- `Content-Type: text/html; charset=UTF-8` est identique à celui du `GET` (étape 1 de la partie 1) : `HEAD` annonce ce que renverrait un `GET` ;
- `Content-Length` est absent, alors que le `GET` indiquait `387`. La page étant générée par PHP, sa taille n'est connue qu'une fois le corps produit, et `HEAD` n'en envoie pas ;
- `ETag` et `Last-Modified` sont absents : contrairement à la page statique de l'étape 6, une page PHP dynamique n'est pas validée par le cache ;
- `Server` et `X-Powered-By` révèlent les versions d'Apache et de PHP, comme à l'étape 1.

`HEAD` sert à vérifier qu'une ressource existe (code `200` ou `404`), à connaître son type, sa taille ou sa date de modification sans la télécharger. On l'utilise pour les tests de disponibilité d'un site, les vérificateurs de liens et la validation de cache.

**4. Combien de paquets faut-il pour ouvrir une connexion TCP ? À quoi sert chacun ?**

**Trois** (paquets n° 1 à 3, figure 20). `[SYN]` : le client demande l'ouverture. `[SYN, ACK]` : le serveur accepte et acquitte. `[ACK]` : le client confirme, la connexion est établie. La fermeture, elle, demande quatre paquets (n° 12 à 15).

**5. Quelles informations Wireshark montre-t-il pour un site en HTTPS, et lesquelles cache-t-il ?**

Il montre l'adresse IP du serveur, le port `443`, le nom du site (`SNI=fr.wikipedia.org` dans le Client Hello), ainsi que la taille et le moment des paquets. Il cache l'URL complète, les en-têtes, les cookies, les données de formulaire et le contenu des pages, qui apparaissent comme des `Application Data` chiffrées (figure 29).