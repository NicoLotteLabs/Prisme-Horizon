# Prisme Horizon · V8

**Que reste-t-il d’une note deux secondes après l’avoir entendue ?**

[Télécharger la V8](https://raw.githubusercontent.com/NicoLotteLabs/Prisme-Horizon/main/Prism-Horizon-V8.html) avec « Enregistrer le lien sous… », puis ouvrir le fichier HTML dans Edge ou Chrome sur ordinateur. On peut aussi [télécharger le ZIP](https://github.com/NicoLotteLabs/Prisme-Horizon/archive/refs/heads/main.zip) et le décompresser.

1. Ouvrez un WAV ou un MP4 contenant une piste audio compatible avec votre navigateur. L’analyse se fait sur votre appareil.
2. Essayez **Arrêter la rotation** et une trace de deux secondes. Mettez la lecture en pause, puis faites glisser la scène pour voir la même phrase sous un autre angle.
3. Réglez la trace de 0,5 à 6 secondes. Les anciennes billes s’effacent progressivement.

La hauteur dans la scène suit la fréquence sur une échelle logarithmique. Le rayon des billes dépend de l’amplitude du pic spectral, avec une échelle adaptée à l’enregistrement. La trajectoire horizontale est un choix graphique. La rotation de la caméra est indépendante du son.

Sur un mixage mono ou stéréo, quatre couleurs suivent jusqu’à quatre pics spectraux. Une couleur peut passer d’un instrument à l’autre. Avec quatre canaux décodés en préanalyse, chaque canal fournit son pic dominant. À partir de 192 Mio ou si la préanalyse échoue, l’application tente une analyse en direct du mixage.

## English · V8

Save [Prism-Horizon-V8.html](https://raw.githubusercontent.com/NicoLotteLabs/Prisme-Horizon/main/Prism-Horizon-V8.html) locally and open it in desktop Edge or Chrome. Drop a WAV or a compatible MP4 onto the page. Audio stays on your device. **Arrêter la rotation** freezes the camera. Drag to orbit and adjust **Trace** for 0.5–6 seconds of history.

Height reflects frequency and sphere size reflects relative spectral amplitude. The horizontal curves are drawn by the program. Colors track up to four spectral peaks in a mix and may switch between instruments.

## Version originale · 1.0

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