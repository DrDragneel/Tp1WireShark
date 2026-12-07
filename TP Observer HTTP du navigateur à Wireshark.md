# TP: Observer HTTP : du navigateur à Wireshark

Architectures et applications web 

## Objectif et préparation

**Objectif :** observer le même échange HTTP à deux niveaux. D'abord **dans le navigateur**, qui montre les requêtes déjà décodées ; puis **dans Wireshark**, qui montre les paquets qui circulent réellement sur le réseau, couche par couche.

Pour voir HTTP « en clair », on travaille sur le serveur local (`http://localhost`), sans HTTPS. On verra à la fin ce que change HTTPS.

**Pourquoi ce TP ?** Un développeur web passe une grande partie de son temps à comprendre pourquoi une page ne fait pas ce qu'il attend : formulaire qui n'envoie rien, page blanche, données qui n'arrivent pas, site lent. Presque toujours, la réponse se trouve dans ce qui a **réellement** été envoyé et reçu. Le navigateur et Wireshark sont les deux outils qui montrent cette réalité, au lieu de ce que l'on croit avoir programmé.

Dans ce document, chaque étape est suivie d'un encadré **Pourquoi ?** : le but de l'action, puis son utilité concrète quand on développe ou qu'on cherche une panne.

### Préparer deux pages de test

Dans VS Code, créer ces deux fichiers dans le dossier de votre application (dossier au choix créer lors de l'installation de votre environnement) (`C:\xampp\htdocs\mondossier` sous Windows, `/var/www/html/mondossier` sous Linux).

`formulaire.php` : une page qui reçoit un nom en GET ou en POST.

```php
<?php
$nom = $_POST['nom'] ?? $_GET['nom'] ?? '';
?>
<!DOCTYPE html>
<html lang="fr">
<head><meta charset="UTF-8"><title>Test HTTP</title></head>
<body>
  <h1>Bonjour <?= htmlspecialchars($nom) ?></h1>

  <form method="get">
    <input name="nom" placeholder="Votre nom">
    <button>Envoyer en GET</button>
  </form>

  <form method="post">
    <input name="nom" placeholder="Votre nom">
    <button>Envoyer en POST</button>
  </form>
</body>
</html>
```

`redirige.php` : une page qui renvoie immédiatement vers la précédente.

```php
<?php
header('Location: formulaire.php');
exit;
```

Vérifier que `http://localhost/mondossier/formulaire.php` s'affiche.

> **Pourquoi ?** On observe des pages simples que l'on a écrites soi-même : on sait exactement ce qu'elles doivent produire, donc tout écart vient du réseau ou du serveur, pas d'un code inconnu.
>
> **En pratique :** face à un bug, un bon développeur commence par créer une **reproduction minimale** : la plus petite page possible qui montre le problème. C'est ce qui permet de l'isoler, puis de le décrire à un collègue ou dans un ticket.

## Partie 1 : Observer dans le navigateur

**Ouvrir l'outil.** Dans Firefox ou Chrome, appuyer sur **F12**, puis choisir l'onglet **Réseau** (*Network*). Cocher **Désactiver le cache** et **Conserver les journaux** (*Persist logs* / *Preserve log*). Laisser cet onglet ouvert pendant toute la partie.

> **Pourquoi ?** L'onglet Réseau montre chaque échange entre la page et le serveur. *Désactiver le cache* oblige le navigateur à tout redemander, pour voir le comportement réel du serveur. *Conserver les journaux* garde les requêtes quand la page change, sinon une redirection efface ce qu'on voulait observer.
>
> **En pratique :** c'est le **premier réflexe de débogage** d'un développeur web. Il dit immédiatement de quel côté chercher : si la requête n'est jamais partie, le bug est dans le HTML ou le JavaScript ; si elle est partie et que la réponse est fausse, il est dans le PHP ou la base.

**Étape 1 — Une requête simple.** Charger `http://localhost/mondossier/formulaire.php`. Une ligne apparaît : cliquer dessus. Relever dans le tableau ci-dessous ce que montrent les rubriques *En-têtes* (*Headers*) et *Réponse* (*Response*).

| Élément à relever | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête |  |
| URL complète | En-têtes |  |
| Code de statut | En-têtes, ligne de statut |  |
| Version de HTTP | En-têtes |  |
| `Host` | En-têtes de requête |  |
| `User-Agent` | En-têtes de requête |  |
| `Content-Type` | En-têtes de réponse |  |
| `Content-Length` | En-têtes de réponse |  |
| `Server` | En-têtes de réponse |  |
| Durée totale | Onglet Délais (*Timings*) |  |

> **Pourquoi ?** Une requête et sa réponse ne se résument pas à la page affichée : les en-têtes disent au navigateur comment interpréter le contenu. Les relever apprend à lire un échange HTTP complet.
>
> **En pratique :**
>
> - Un mauvais `Content-Type` fait afficher du HTML comme du texte brut, ou fait échouer `response.json()` dans une API.
> - `Content-Length` à 0 ou très faible signale souvent une erreur PHP qui a interrompu la page (la fameuse page blanche).
> - L'en-tête `Server` révèle parfois la version d'Apache ou de PHP : une information utile à un attaquant, que l'on masque en production.
> - La durée indique si une page est lente à cause du serveur (attente) ou du réseau (téléchargement).

**Étape 2 — Envoyer en GET.** Saisir un nom dans le premier formulaire et cliquer sur *Envoyer en GET*. Observer la barre d'adresse : le nom apparaît dans l'URL (`?nom=...`). Dans l'outil, ouvrir la requête puis la rubrique **Paramètres** (*Payload*).

> **Pourquoi ?** On constate qu'en GET les données voyagent **dans l'URL**, et qu'elles arrivent en PHP dans `$_GET`.
>
> **En pratique :** une URL est enregistrée dans l'historique, les favoris, les journaux du serveur et peut être partagée. GET convient donc aux recherches, filtres et pages que l'on veut pouvoir mettre en favori, et jamais aux mots de passe ni aux données personnelles. Quand `$_GET['nom']` est vide côté PHP, on vérifie ici si le paramètre est bien dans l'URL et s'il porte le bon nom (l'attribut `name` du champ).

**Étape 3 — Envoyer en POST.** Utiliser le second formulaire. L'URL ne change pas. Ouvrir la requête : la méthode est `POST` et le nom se trouve dans le **corps** de la requête (rubrique *Requête* / *Payload*). Noter la valeur de l'en-tête `Content-Type` de la requête.

> **Pourquoi ?** En POST, les données voyagent **dans le corps** de la requête, et le `Content-Type` dit comment elles sont encodées (`application/x-www-form-urlencoded` pour un formulaire classique).
>
> **En pratique :** POST sert à tout ce qui modifie des données (inscription, commande, suppression). Un bug classique : du JavaScript envoie du JSON (`application/json`) et le PHP lit `$_POST`, qui reste vide ; il faut alors lire `php://input`. On le diagnostique en quelques secondes en regardant cet en-tête.

**Étape 4 — Une erreur 404.** Charger `http://localhost/mondossier/absent.php`. Relever le code de statut et ce qu'affiche la page.

> **Pourquoi ?** On apprend à reconnaître une erreur à son code, sans se fier à ce qu'affiche la page.
>
> **En pratique :** un 404 indique une faute dans le chemin, un fichier absent ou une règle de réécriture mal écrite. Un 500 indique une erreur dans le code serveur : il faut alors lire le journal d'erreurs PHP. Savoir distinguer les deux fait gagner beaucoup de temps. Les codes comptent aussi pour une API : le client JavaScript s'appuie sur eux pour savoir si l'opération a réussi.

**Étape 5 — Une redirection.** Charger `http://localhost/mondossier/redirige.php`. Deux requêtes apparaissent. Relever le code de la première (302) et la valeur de son en-tête `Location`, puis expliquer ce qu'a fait le navigateur.

> **Pourquoi ?** Une redirection, ce sont deux allers-retours : le serveur répond « va voir ailleurs » (`Location`), puis le navigateur fait une nouvelle requête. Sans l'outil, on ne voit que la page finale.
>
> **En pratique :** les redirections sont partout : après une connexion, après l'envoi d'un formulaire (motif Post/Redirect/Get, chapitre 5), de HTTP vers HTTPS. Pannes typiques : une **boucle de redirection** (« trop de redirections »), des données de formulaire perdues, ou l'erreur PHP *headers already sent* quand `header()` est appelé après un affichage.

**Étape 6 — Le cache (304).** Décocher **Désactiver le cache**, puis recharger deux fois une page statique, par exemple une image ou un fichier `.html`. Relever le code obtenu au second chargement et les en-têtes `If-Modified-Since` ou `If-None-Match` envoyés par le navigateur. Recocher ensuite la case.

> **Pourquoi ?** Le code 304 montre que le navigateur garde des copies et demande seulement au serveur si elles ont changé. C'est le cache HTTP.
>
> **En pratique :** le cache accélère les sites et soulage les serveurs (chapitre 9). C'est aussi la cause du problème le plus fréquent chez les débutants : « j'ai modifié mon CSS mais rien ne change ». Le réflexe : vérifier ici si le fichier est servi depuis le cache, recharger avec Ctrl+F5, et en production changer le nom du fichier (`style.css?v=2`).

**Étape 7 — Un vrai site.** Charger un site d'actualité ou de l'école. Faire un clic droit sur l'en-tête des colonnes et afficher la colonne **Protocole**. En bas de l'outil, relever : nombre de requêtes, volume transféré, temps de chargement complet. Noter les versions de HTTP utilisées (`http/1.1`, `h2`, `h3`).

> **Pourquoi ?** Une vraie page charge des dizaines, voire des centaines de ressources (images, scripts, polices, publicités). On mesure ce que coûte réellement l'affichage d'un site.
>
> **En pratique :** c'est le point de départ de tout travail de **performance** : repérer l'image trop lourde, le script qui bloque, la requête qui échoue en silence. La colonne Protocole montre aussi que les sites modernes utilisent HTTP/2 ou HTTP/3, qui envoient plusieurs ressources en même temps sur une seule connexion.

## Partie 2 : Installer Wireshark 

Wireshark capture les paquets qui passent par une carte réseau et les décode.

*Windows :* télécharger l'installateur sur wireshark.org. Pendant l'installation, **garder Npcap coché**, puis, dans l'installateur de Npcap, cocher **Support loopback traffic** : c'est ce qui permet de capturer les échanges avec `localhost`.

*Linux :*

```bash
sudo apt update
sudo apt install wireshark
# Répondre « Oui » à la question : les non-superutilisateurs peuvent-ils capturer ?
sudo usermod -aG wireshark $USER
# Se déconnecter puis se reconnecter pour que le groupe soit pris en compte
```

Si la question n'est pas apparue : `sudo dpkg-reconfigure wireshark-common`.

**Règle d'usage :** on ne capture que sur sa propre machine ou sur un réseau où l'on y est autorisé. Capturer le trafic d'autres personnes sans autorisation est illégal.

> **Pourquoi un second outil ?** Le navigateur ne montre que ses propres requêtes, déjà décodées. Wireshark voit **tout** ce qui passe sur la carte réseau, quel que soit le programme, et descend sous HTTP : adresses IP, ports, connexions TCP, DNS.
>
> **En pratique :** on l'utilise quand le navigateur ne suffit plus : une application mobile ou un objet connecté qui appelle votre API, un serveur PHP qui appelle un autre service, une connexion qui échoue avant même qu'une réponse HTTP existe (*connection refused*, délai dépassé). Les administrateurs réseau et les équipes de sécurité s'en servent aussi au quotidien.

## Partie 3 : Capturer et analyser avec Wireshark 

**Étape 1 : Choisir l'interface.** Lancer Wireshark. La page d'accueil liste les interfaces avec une petite courbe d'activité. Choisir l'interface de la boucle locale :

- Windows : **Adapter for loopback traffic capture** ;
- Linux : **Loopback: lo**.

Dans le champ *filtre de capture* au-dessus de la liste, saisir `tcp port 80` pour ne garder que le trafic web en clair.

> **Pourquoi ?** Une machine a plusieurs interfaces : Wi-Fi, Ethernet, boucle locale. Les échanges avec `localhost` ne sortent jamais sur le Wi-Fi : ils passent par la boucle locale. Le filtre de capture limite l'enregistrement au trafic web.
>
> **En pratique :** l'erreur la plus fréquente avec Wireshark est de capturer sur la mauvaise interface et de ne rien voir. Le choix dépend d'où tourne le serveur : en local, la boucle ; sur Internet, l'interface réseau. Sur un serveur très actif, un filtre de capture évite de remplir le disque en quelques minutes.

**Étape 2 : Lancer une capture.** Double-cliquer sur l'interface : la capture démarre. Dans le navigateur, recharger `http://localhost/mondossier/formulaire.php` (Ctrl+F5). Revenir dans Wireshark et cliquer sur le **carré rouge** pour arrêter.

> **Pourquoi ?** On lance la capture, on provoque l'action, on arrête : la capture ne contient que ce qui nous intéresse.
>
> **En pratique :** c'est la méthode pour déboguer : une capture **courte et ciblée** autour du moment où le bug se produit. Une capture de dix minutes contient des milliers de paquets inutiles. Le Ctrl+F5 garantit que le navigateur envoie vraiment une requête au lieu d'utiliser son cache.

**Étape 3 : Filtrer.** Dans la barre *filtre d'affichage* (en haut, fond vert quand le filtre est valide), saisir `http` et valider. Il reste deux lignes : la requête `GET /mondossier/formulaire.php` et la réponse `HTTP/1.1 200 OK`.

> **Pourquoi ?** Même une capture courte contient des dizaines de paquets. Le filtre d'affichage n'efface rien : il masque ce qui ne correspond pas.
>
> **En pratique :** savoir filtrer, c'est trouver l'aiguille dans la botte de foin : la requête qui échoue, les réponses en erreur (`http.response.code >= 400`), le trafic d'une seule machine. On peut changer de filtre autant de fois qu'on veut sans refaire la capture.

**Étape 4 : Lire les couches.** Cliquer sur la ligne de la requête. Le panneau du milieu détaille le paquet, une ligne par couche. Compléter le tableau en dépliant chaque ligne :

| Couche (cours, ch. 1.4) | Ligne dans Wireshark | Information à relever |
| --- | --- | --- |
| Accès réseau | *Null/Loopback* ou *Ethernet II* | Type de trame |
| Internet | *Internet Protocol* | Adresse source, adresse destination |
| Transport | *Transmission Control Protocol* | Port source, port destination |
  | Application | *Hypertext Transfer Protocol* | Méthode, chemin, en-têtes |

Le panneau du bas montre les mêmes octets en hexadécimal : cliquer sur un en-tête HTTP surligne les octets correspondants.

> **Pourquoi ?** On voit concrètement le modèle en couches du cours (chapitre 1.4) : chaque couche ajoute son en-tête autour de la précédente.
>
> **En pratique :** quand « ça ne marche pas », on cherche **à quelle couche** est la panne, du bas vers le haut. Mauvaise adresse IP : le client parle au mauvais serveur. Mauvais port : Apache écoute sur 8080 alors qu'on appelle le port 80. Si IP et port sont bons, le problème est dans HTTP, donc dans l'application. Cette démarche méthodique évite de modifier son code au hasard.

**Étape 5 : La connexion TCP.** Remplacer le filtre par `tcp.port == 80`. Avant la requête HTTP, repérer les trois paquets de la **poignée de main TCP** : `[SYN]`, `[SYN, ACK]`, `[ACK]`. Après la réponse, repérer les paquets `[FIN, ACK]` qui ferment la connexion (ils peuvent arriver plus tard si la connexion est gardée ouverte, *keep-alive*). Dessiner ce dialogue client-serveur dans le compte rendu.

> **Pourquoi ?** Avant tout échange HTTP, le client et le serveur ouvrent une connexion TCP en trois messages. On voit que HTTP repose sur TCP.
>
> **En pratique :** la poignée de main est un diagnostic très fiable.
>
> - Un `[SYN]` sans réponse : serveur arrêté ou pare-feu qui bloque.
> - Un `[RST]` en réponse : rien n'écoute sur ce port (Apache ou MySQL non démarré).
> - Le temps entre `[SYN]` et `[SYN, ACK]` mesure la latence du réseau.
>
> On comprend aussi l'intérêt du *keep-alive* : garder la connexion ouverte évite de refaire cette poignée de main pour chaque image ou script.

**Étape 6 : Suivre le flux.** Clic droit sur la requête HTTP > **Suivre** > **Flux TCP** (*Follow > TCP Stream*). Une fenêtre affiche tout l'échange sous forme de texte : la requête en rouge, la réponse en bleu. Comparer avec ce qu'affichait l'outil du navigateur en partie 1.

> **Pourquoi ?** On reconstitue la conversation complète, octet par octet, telle qu'elle a circulé, sans la mise en forme du navigateur.
>
> **En pratique :** cette vue révèle des défauts invisibles ailleurs : un espace ou une ligne vide avant `<?php` (cause de l'erreur *headers already sent*), un caractère invisible en début de fichier, un message d'erreur PHP glissé au milieu d'une réponse JSON qui la rend illisible pour le JavaScript, un mauvais encodage des accents.

**Étape 7 : Voir un formulaire passer.** Relancer une capture (aileron bleu ou Ctrl+E), envoyer un nom avec le formulaire POST, puis arrêter. Appliquer le filtre :

```
http.request.method == "POST"
```

Déplier *HTML Form URL Encoded* : le nom saisi apparaît **en clair**. Un mot de passe envoyé de la même façon serait lisible par quiconque capture le trafic. C'est la raison d'être de HTTPS.

> **Pourquoi ?** On constate de ses propres yeux que, sans chiffrement, n'importe qui sur le chemin peut lire les données d'un formulaire.
>
> **En pratique :** c'est l'argument concret pour la règle du chapitre 8 : **HTTPS partout**, et jamais de mot de passe ou de donnée personnelle sur une page en HTTP. Sur un Wi-Fi public, cette capture est à la portée de tous. C'est aussi ainsi que l'on vérifie, lors d'un audit, qu'aucune donnée sensible ne circule en clair.

**Étape 8 : La résolution DNS.** Arrêter la capture, puis en démarrer une nouvelle sur l'interface réseau principale (*Wi-Fi* ou *Ethernet*), **sans filtre de capture**. Dans un terminal, lancer `nslookup www.wikipedia.org`, puis arrêter. Filtre d'affichage : `dns`. Repérer la requête (*Standard query A*) et la réponse qui contient l'adresse IP. Comparer avec l'affichage de `nslookup`.

> **Pourquoi ?** On voit l'étape qui précède toute visite d'un site : traduire le nom en adresse IP (chapitre 1.3).
>
> **En pratique :** beaucoup de pannes « le site ne répond pas » sont en réalité des pannes DNS : nom de domaine mal configuré, enregistrement pas encore propagé après une mise en ligne, faute de frappe dans le nom d'un serveur de base de données. Si aucune réponse DNS n'arrive, inutile de chercher dans le code PHP.

**Étape 9 : Ce que change HTTPS.** Toujours sur l'interface principale, relancer une capture, ouvrir `https://fr.wikipedia.org` dans le navigateur, puis arrêter. Filtre : `tls`.

- Repérer le **Client Hello** : déplier *Transport Layer Security* et trouver le nom du site (*Server Name Indication*). Le nom du site visité reste visible.
- Repérer les paquets **Application Data** : leur contenu est illisible. On ne voit ni l'URL complète, ni les en-têtes, ni les données des formulaires.
- Si le filtre `tls` n'affiche presque rien, le navigateur utilise peut-être HTTP/3 : essayer le filtre `quic`.

> **Pourquoi ?** On vérifie ce que HTTPS protège (le contenu, l'URL, les en-têtes) et ce qu'il laisse visible (le nom du site, les adresses IP, le volume échangé).
>
> **En pratique :** puisque le contenu est chiffré, Wireshark ne suffit plus pour déboguer une application en HTTPS. On utilise alors les outils du navigateur (partie 1), qui voient les données avant le chiffrement, ou les journaux du serveur. C'est pour cela que l'on garde un environnement de développement local, en HTTP, où l'on peut tout observer.

**Étape 10 — Enregistrer.** Menu **Fichier > Enregistrer sous**, format `.pcapng`, dans `campusshop/captures/tp2-http.pcapng`.

> **Pourquoi ?** Une capture enregistrée peut être rouverte, analysée plus tard ou par quelqu'un d'autre.
>
> **En pratique :** on joint une capture à un rapport de bug, on l'envoie à un collègue ou à l'hébergeur, on compare une capture « avant » et « après » une correction. Attention : une capture peut contenir des mots de passe ou des cookies de session ; on ne la partage qu'avec prudence.

## Fiche de débogage : quel outil pour quel symptôme ?

| Symptôme | Où regarder en premier | Ce qu'on cherche |
| --- | --- | --- |
| Le formulaire n'envoie rien | Navigateur, onglet Réseau | La requête est-elle partie ? Avec quelle méthode et quels champs ? |
| `$_POST` ou `$_GET` est vide en PHP | Navigateur, Paramètres et en-têtes | Le nom du champ (`name`), la méthode, le `Content-Type` |
| Page blanche ou erreur 500 | Journal d'erreurs PHP, puis navigateur | Le message d'erreur, la taille de la réponse |
| Erreur 404 | Navigateur | Le chemin exact demandé |
| « Trop de redirections » | Navigateur, Conserver les journaux | La chaîne de 301/302 et leurs `Location` |
| Mes modifications CSS n'apparaissent pas | Navigateur | Ressource servie depuis le cache (304) |
| Site lent | Navigateur, colonne Durée et Délais | La ressource la plus lente ou la plus lourde |
| Le site ne répond pas du tout | Wireshark, filtres `dns` puis `tcp` | Réponse DNS ? `[SYN]` sans réponse ou `[RST]` ? |
| Une application mobile ou un autre serveur n'arrive pas à joindre l'API | Wireshark | La requête envoyée et la réponse reçue |
| Le JavaScript n'arrive pas à lire la réponse JSON | Navigateur (Réponse) ou Wireshark (flux TCP) | Du texte parasite (erreur PHP, espace) dans la réponse |

## Mémo des filtres Wireshark

| Filtre d'affichage | Ce qu'il garde |
| --- | --- |
| `http` | Les messages HTTP en clair |
| `http.request` | Les requêtes seulement |
| `http.response.code == 404` | Les réponses 404 |
| `http.request.method == "POST"` | Les envois de formulaire en POST |
| `tcp.port == 80` | Tout le trafic TCP sur le port 80, poignée de main comprise |
| `tcp.flags.syn == 1` | Les ouvertures de connexion |
| `dns` | Les requêtes et réponses DNS |
| `tls` | Les échanges HTTPS (chiffrés) |
| `ip.addr == 192.168.1.10` | Ce qui part de cette adresse ou y arrive |

Un filtre de **capture** (`tcp port 80`, syntaxe sans `==`) choisit ce qui est enregistré ; un filtre d'**affichage** (`tcp.port == 80`) choisit ce qui est montré, et peut être changé à tout moment.

## Partie 4 : Versionner le travail 

Rédiger le compte rendu dans `compte-rendu-monitoring-httpd.md`, avec les deux tableaux remplis et quelques captures d'écran, puis :

```bash
git add formulaire.php redirige.php captures/tp2-http.pcapng compte-rendu-monitoring-httpd.md
git commit -m "TP : observation de HTTP (navigateur et Wireshark)"
git push
```

> **Pourquoi ?** Le compte rendu, les pages de test et la capture forment un dossier complet que l'on peut retrouver et rejouer.
>
> **En pratique :** en entreprise, chaque correction de bug est accompagnée d'un commit qui dit ce qui a changé et pourquoi. Des commits réguliers et bien nommés permettent de retrouver quand un bug est apparu et de revenir à une version qui fonctionnait.

## Questions et livrables

**Questions à traiter dans le compte rendu :**

1. Pourquoi dit-on que HTTP est sans état ? Qu'est-ce qui permet malgré tout au serveur de reconnaître un visiteur ?
2. Où se trouvent les données d'un formulaire envoyé en GET ? en POST ? L'une des deux est-elle sûre sans HTTPS ?
3. Que contient la réponse à une requête `HEAD` ? (Tester avec `curl -I`, ou `curl.exe -I` sous Windows.)
4. Combien de paquets faut-il pour ouvrir une connexion TCP ? À quoi sert chacun ?
5. Quelles informations Wireshark montre-t-il pour un site en HTTPS, et lesquelles cache-t-il ?

**Livrables :**

- [ ] Lien du dépôt contenant `formulaire.php`, `redirige.php`, la capture `.pcapng` et `compte-rendu-monitoring-httpd.md`.
- [ ] Dans le compte rendu : les deux tableaux remplis, le schéma de la poignée de main TCP et une capture d'écran du flux TCP suivi (partie 3, étape 6).
