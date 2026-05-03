# 📍 LAB 13 : Création d'une Application de Localisation avec OpenStreetMap

## 🎯 Objectifs Pédagogiques
- Concevoir une application Android de A à Z avec un IDE moderne et une gestion de dépendances via Kotlin DSL (`build.gradle.kts`).
- Intégrer et utiliser la bibliothèque libre **OSMDroid** (OpenStreetMap) comme alternative à Google Maps.
- Capter les coordonnées géographiques du terminal et gérer dynamiquement les nouvelles permissions Android 6.0+.
- Sécuriser l'application pour autoriser le trafic réseau local via une configuration `network_security_config`.
- Échanger des données bidirectionnelles (envoi et réception de position) avec un backend PHP/MySQL utilisant la technologie PDO de manière asynchrone (via la librairie Volley).

---

## 🏗️ Architecture et Composants du Projet

Ce laboratoire met en œuvre une infrastructure complète `Client ↔ Serveur` via des appels d'API.

### 🖥️ 1. Le Backend (API REST en PHP / MySQL)
Le dossier `backend/` centralise la logique de stockage et de fourniture de données.
- **`localisation.sql`** : Permet l'initialisation de la base de données `map_project` et de sa table `positions`. Elle stocke la latitude, la longitude, la date et un identifiant unique de smartphone.
- **`createPosition.php`** : Un Endpoint recevant une charge utile `POST` envoyée par Android. Il utilise une requête préparée (`INSERT INTO`) avec des paramètres nommés PDO pour enregistrer le point kilométrique de manière hautement sécurisée.
- **`getPosition.php`** : Un Endpoint interrogé sans paramètre qui renvoie (`SELECT *`) un tableau JSON contenant l'intégralité de l'historique de déplacement de tous les capteurs recensés, triés par les dates d'enregistrement les plus récentes.

### 📱 2. Le Frontend (Application Android - Java)
L'application réside dans `android/`. Elle se sépare en deux écrans majeurs :
- **`MainActivity.java`** : C'est le centre de contrôle et le capteur aveugle. Il demande de manière interactive les droits pour lire les senseurs GPS (`ACCESS_FINE_LOCATION`) lors du premier démarrage. Il déclenche une boucle `LocationListener` qui s'exécute à l'arrière-plan pour rafraîchir la donnée toutes les minutes ou tous les 150 mètres et poste les informations au serveur via **Volley**. L'identifiant matériel unique de la machine (l'`ANDROID_ID`) est utilisé en guise d'IMEI à des fins de compatibilité sur les versions d'Android récentes.
- **`GoogleMapActivity.java`** *(le lecteur OSM)* : Activité démarrée pour visualiser le parcours. Le composant `MapView` de **OSMDroid** charge de manière autonome les tuiles cartographiques de TileSourceFactory.MAPNIK. À l'ouverture, l'activité récupère la liste des `positions` en JSON (provenant de `getPosition.php`), parse ce tableau avec `JSONArray`, et dépose pour chacune des coordonnées un objet `Marker` centré exactement sur les points de la carte avec une ancre calibrée.

---

## 🛠️ Étapes et Fonctionnement

### Etape 1 : Le Paramétrage du Projet ⚙️
Le projet a été déclaré sur un `minSdk = 24` pour un support moderne. 
Il intègre les dépendances vitales que sont `Volley` et `OSMDroid`. 
Une étape cruciale, depuis les limitations de l'API 28 (Android 9.0+), a consisté à rédiger un fichier ressource `xml/network_security_config.xml` pour autoriser le trafic en clair (HTTP) sur la boucle de retour locale `10.0.2.2` (identifiant l'adresse localhost/WAMP d'une machine hôte depuis un émulateur).

### Etape 2 : Construction de l'Interface 📐
Le point de lancement ne comporte qu'un simple `ConstraintLayout` affichant un bouton d'ouverture de l'écran Map.
Le lecteur OSM (`activity_google_map.xml`) emploie un conteneur standard en plein écran du type `org.osmdroid.views.MapView`.

### Etape 3 : Programmation du cycle Client-Serveur 🔄
La méthode `addPosition(lat, lon)` déclenche un cycle de communication HTTP :
1. Rassemblement asynchrone des variables (Lat/Lon/Date/ID).
2. Constitution d'un dictionnaire d'envoi.
3. Exécution d'une `StringRequest` placée dans le `RequestQueue` réseau.
*Le serveur reçoit, traite la requête dans un objet PDO et répond un JSON `success: true`.*

### Etape 4 : L'Initialisation d'OSM et Dessin Graphique 🗺️
Dans le constructeur de l'interface cartographique :
```java
// Configuration préalable obligatoire d'OSMDroid
Configuration.getInstance().load(getApplicationContext(), getSharedPreferences("prefs", MODE_PRIVATE));
// Lancement
map = findViewById(R.id.map);
map.setTileSource(TileSourceFactory.MAPNIK);
// Réglages des interactions
map.setBuiltInZoomControls(true);
```
Après quoi la méthode de rafraichissement exécute son parcours du JSON récupéré du backend pour peupler son interface superposée (`map.getOverlays().add(marker);`).

---

## 🚀 Guide de Test et Optimisations

1. **Vérification du Serveur** : Importez `localisation.sql` sur votre hébergement local MySQL. Modifiez les URL HTTP des fichiers Java selon votre contexte réel : `http://10.0.2.2/` pour un émulateur de machine locale, ou votre IP Wifi locale (ex: `http://192.168.1.50/`) pour un test avec votre véritable Smartphone physique.
2. **Acceptation de Consentement** : Dès le premier lancement de l'App, veuillez accepter le prompt système autorisant le traçage. 
3. **Simuler la réalité** : Bougez physiquement ou forcez le déplacement via l'onglet de localisation des *Extended controls* de votre émulateur.
4. **Vérifier l'historique** : Cliquez sur *"Afficher la Map"* : Vous devriez observer le chargement interactif de la map et l'apparition de vos plots personnalisés pour chaque mouvement tracé.

### Bonnes Pratiques Mises en place :
- **Sécurité SGBD** : L'utilisation de Requêtes Préparées PDO (Prepare / Execute bindings).
- **Protection des données (Privacy)** : Remplacement de l'IMEI strict (soumis à un accès restreint du TelephonyManager déprécié) par le composant `Secure.ANDROID_ID`, qui respecte les nouvelles normes d'encapsulation.
- **Ressources** : La séparation claire des couches MVC tant côté client que côté serveur.
