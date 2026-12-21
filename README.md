# Prisme Horizon

**Quelle forme prend une musique quand on la regarde de côté ?**

Prisme Horizon dessine quatre trajectoires dans l’espace à partir de la musique que vous choisissez. Tournez autour des traces, arrêtez la lecture sur un accord et gardez une image de cet instant.

## Essayer

1. Téléchargez [index.html](https://raw.githubusercontent.com/NicoLotteLabs/Prisme-Horizon/main/index.html) avec « Enregistrer le lien sous… », ou téléchargez le dépôt via **Code → Download ZIP** et décompressez-le.
2. Ouvrez `index.html` dans Edge ou Chrome sur ordinateur. Aucune installation ni connexion requise.
3. Cliquez sur **Écouter** pour découvrir *Éclats*, la démo originale de 32 secondes, ou déposez un WAV ou MP3 dans la fenêtre.

| Commande | Effet |
|---|---|
| Glisser sur la scène, molette, double-clic | Tourner, zoomer, revenir de face |
| Amplitude, Trace, Longueur | Régler le mouvement, la durée de l’historique et la profondeur |
| Boutons de couleur | Masquer ou réafficher un tracé sans modifier le mixage |
| H / Échap | Masquer / retrouver les commandes |
| Instantané PNG | Enregistrer l’image sans interface |

## Comment ça marche

Le navigateur décode le fichier localement. Une analyse fréquentielle dix fois par seconde mesure l’énergie et le centre de chaque bande entre 35 Hz et 7,9 kHz. Une note et ses harmoniques peuvent apparaître dans plusieurs bandes. Les quatre formes ne correspondent donc pas nécessairement à quatre instruments. Le rendu utilise une projection 3D sur Canvas et Web Audio pour l’analyse.

Le décodage complet peut prendre du temps et de la mémoire, surtout pour les morceaux longs. La prise en charge des codecs dépend du navigateur. Les fichiers restent sur votre appareil. La page n’envoie aucune donnée à un serveur.

## English

Download and open `index.html` locally in a desktop browser. Play the built-in demo or drop a WAV or MP3 onto the scene. Drag to rotate, scroll to zoom, double-click to reset. Pause to explore the trails. **Instantané PNG** saves a clean image. The four shapes represent frequency bands, not isolated instruments. All audio processing runs locally.

## Crédits

Développé par NicoLotte Labs avec l’aide de ChatGPT. Inspiré par les visualisations musicales de Stephen Malinowski et sa question sur l’ombre d’une note. Code et démo originale sous licence MIT. Les fichiers musicaux ouverts par les utilisateurs conservent leurs droits respectifs.