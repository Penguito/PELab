# PELab

<p align="center">
  <img src="docs/assets/pelab-icon.png" alt="Icône PELab" width="128">
</p>

[English](README.md) | [简体中文](README.zh-CN.md) | **Français**

## Présentation

PELab (Penguito Effect Lab) est un projet Android de prise de vue et de retouche photo développé de zéro pour explorer et illustrer le rendu graphique sur mobile. L’application permet de prendre des photos avec des filtres en temps réel ou d’importer une image locale, de la retoucher, puis de prévisualiser le résultat et de l’enregistrer dans la galerie.

## Fonctionnalités principales

### 1. Prise de vue en temps réel

<table>
  <tr><th align="center" nowrap>Fonctionnalité</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Changement de caméra</td><td>Touchez le bouton de changement de caméra pour passer de la caméra avant à la caméra arrière, ou inversement, dans l’aperçu en direct.</td></tr>
  <tr><td align="center" nowrap>Zoom numérique de 1 à 3×</td><td>Écartez ou rapprochez deux doigts sur l’aperçu pour zoomer ou dézoomer.</td></tr>
  <tr><td align="center" nowrap>Mise au point tactile</td><td>Touchez la zone à mettre au point pour afficher le cercle de mise au point et la commande d’exposition.</td></tr>
  <tr><td align="center" nowrap>Compensation d’exposition</td><td>Faites glisser le soleil à côté du cercle de mise au point vers le haut ou vers le bas pour éclaircir ou assombrir l’aperçu en direct. Les commandes se masquent après environ 3 secondes d’inactivité.</td></tr>
  <tr><td align="center" nowrap>Retouche après la prise de vue</td><td>Appuyez sur le déclencheur pour créer une photo à partir de l’image rendue et l’ouvrir dans l’éditeur avec le filtre appliqué lors de la prise de vue.</td></tr>
</table>

### 2. Filtres LUT

<table>
  <tr><th align="center" nowrap>Fonctionnalité</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Choix du filtre</td><td>Choisissez parmi cinq filtres LUT intégrés dans l’aperçu de la caméra ou pendant la retouche d’une image importée de la galerie.</td></tr>
  <tr><td align="center" nowrap>Réglage de l’intensité</td><td>Déplacez le curseur entre 0 et 100. À 0, l’image s’affiche sans l’effet du filtre. À 100, l’effet est appliqué à pleine intensité.</td></tr>
  <tr><td align="center" nowrap>Comparaison du filtre</td><td>Maintenez le bouton de comparaison enfoncé pour voir temporairement l’image avant le filtre. Relâchez-le pour retrouver l’intensité choisie.</td></tr>
</table>

### 3. Réglages de l’image

<table>
  <tr><th align="center" nowrap>Fonctionnalité</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Lumière</td><td>Réglez la luminosité, le contraste et l’exposition, ou ajustez séparément les zones claires et sombres avec les hautes lumières et les ombres.</td></tr>
  <tr><td align="center" nowrap>Couleur</td><td>Modifiez l’équilibre des couleurs avec la température et la teinte, puis leur intensité avec la saturation et la vibrance.</td></tr>
  <tr><td align="center" nowrap>Détails</td><td>Ajoutez du grain pour donner de la texture ou appliquez un vignettage pour assombrir les bords.</td></tr>
  <tr><td align="center" nowrap>Aperçu en direct et comparaison</td><td>Déplacez un curseur pour voir les changements en temps réel. Maintenez le bouton de comparaison enfoncé pour afficher les réglages par défaut de la catégorie active, puis relâchez-le pour retrouver vos réglages.</td></tr>
</table>

### 4. Recadrage à proportions fixes

<table>
  <tr><th align="center" nowrap>Fonctionnalité</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Choix du format</td><td>Choisissez le format d’origine, 1:1, 4:3, 3:4, 16:9 ou 9:16.</td></tr>
  <tr><td align="center" nowrap>Composition</td><td>Utilisez la grille des tiers pour placer le sujet. Faites glisser l’intérieur du cadre pour le déplacer, ou l’un de ses coins pour le redimensionner en conservant les proportions choisies.</td></tr>
  <tr><td align="center" nowrap>Aperçu du recadrage</td><td>Le recadrage s’applique à l’ouverture de l’aperçu avant enregistrement. Au retour dans l’éditeur, le cadre conserve sa position et sa taille.</td></tr>
</table>

### 5. Importation et enregistrement

<table>
  <tr><th align="center" nowrap>Fonctionnalité</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Importation d’une image locale</td><td>Sélectionnez une image à l’aide du sélecteur système pour l’ouvrir directement dans l’éditeur.</td></tr>
  <tr><td align="center" nowrap>Aperçu et enregistrement</td><td>Prévisualisez le résultat de la retouche, puis enregistrez-le au format JPEG dans la galerie système.</td></tr>
</table>

## Architecture du projet

<p align="center">
  <img src="docs/assets/pelab-architecture.fr.svg" alt="Architecture et dépendances des modules de PELab">
</p>

Chaque flèche pointe vers le module utilisé. La flèche en pointillés entre le module caméra et le SDK indique que le module caméra réutilise les définitions de résolution d’aperçu du SDK.

<table>
  <tr><th align="center" nowrap>Module</th><th>Responsabilité</th></tr>
  <tr><td align="center" nowrap><a href="app/">app</a></td><td>Fournit l’écran d’accueil et les points d’entrée pour la prise de vue et l’importation, et intègre les ressources de l’application.</td></tr>
  <tr><td align="center" nowrap><a href="render-ui/">render-ui</a></td><td>Implémente en Kotlin et XML les écrans de prise de vue, de retouche et d’aperçu avant enregistrement, gère le cycle de vie des <code>Surface</code> et coordonne les modules.</td></tr>
  <tr><td align="center" nowrap><a href="render-core-permission/">render-core-permission</a></td><td>Vérifie et demande les autorisations, puis traite les réponses.</td></tr>
  <tr><td align="center" nowrap><a href="render-core-material/">render-core-material</a></td><td>Charge les filtres et les configurations de réglage, et gère l’importation et l’enregistrement dans la galerie.</td></tr>
  <tr><td align="center" nowrap><a href="render-core-camera/">render-core-camera</a></td><td>Gère les périphériques Camera2 et les sessions d’aperçu, ainsi que le changement de caméra, le zoom, la mise au point et l’exposition.</td></tr>
  <tr><td align="center" nowrap><a href="render-sdk/">render-sdk</a></td><td>Fournit l’API Java <code>RenderEngine</code> et appelle le moteur C++ via JNI sur un thread de rendu dédié. La couche native utilise EGL pour gérer le contexte de rendu et la surface de sortie, et OpenGL ES 3.0 pour traiter les textures.</td></tr>
</table>

L’écran de prise de vue transmet à Camera2 la `Surface` d’entrée créée par `RenderEngine`. Le moteur traite les trames de la caméra et les affiche sur la `SurfaceView`. Les gestes de prise de vue mettent à jour la requête d’aperçu de Camera2, tandis que le curseur du filtre transmet son intensité à `RenderEngine`. L’éditeur utilise une image fixe en entrée et la même API pour mettre à jour les réglages et les filtres.

### Chaîne de rendu

<p align="center">
  <img src="docs/assets/pelab-render-flow.fr.svg" alt="Chaîne de rendu de PELab, passage sans filtre et chemins de sortie">
</p>

<table>
  <tr><th align="center" nowrap>Étape</th><th>Description</th></tr>
  <tr><td align="center" nowrap>Normalisation des entrées</td><td>Les trames de la caméra arrivent dans <code>OES Input Pass</code> via une <code>SurfaceTexture</code>. Les images fixes arrivent dans <code>Bitmap Input Pass</code> sous forme de textures 2D. Les deux chemins produisent des textures RGBA.</td></tr>
  <tr><td align="center" nowrap>Réglages de l’image</td><td><code>Image Pass</code> applique en temps réel les réglages de lumière, de couleur et de détails.</td></tr>
  <tr><td align="center" nowrap>Filtre LUT</td><td>Lorsqu’un filtre est sélectionné et que son intensité est supérieure à 0, <code>Filter Pass</code> mélange l’image réglée avec le résultat de la LUT selon l’intensité choisie. Sinon, l’image réglée passe directement à la sortie.</td></tr>
  <tr><td align="center" nowrap>Aperçu à l’écran</td><td><code>Output Pass</code> affiche la texture finale sur la <code>SurfaceView</code>.</td></tr>
  <tr><td align="center" nowrap>Capture et exportation</td><td>Le SDK lit la texture finale à la demande et l’encode en JPEG. L’éditeur applique le recadrage à l’ouverture de l’aperçu avant enregistrement.</td></tr>
</table>

## Compilation locale

Utilisez JDK 17 et installez Android SDK 36.1, NDK 29.0.14206865 et CMake 3.22.1 avec le gestionnaire de SDK d’Android Studio. Exécutez la commande suivante à la racine du dépôt.

```bash
./gradlew :app:assembleDebug
```

L’APK de débogage est généré dans `app/build/outputs/apk/debug/app-debug.apk`. La version minimale est Android 8.0 (API 26). L’APK inclut les bibliothèques natives pour `arm64-v8a`, `armeabi-v7a` et `x86_64`.

### Versions de la chaîne d’outils

<table>
  <tr><th align="center" nowrap>Composant</th><th>Version</th></tr>
  <tr><td align="center" nowrap>JDK / cible JVM</td><td>17</td></tr>
  <tr><td align="center" nowrap>Plugin Android Gradle</td><td>9.2.1</td></tr>
  <tr><td align="center" nowrap>Wrapper Gradle</td><td>9.4.1</td></tr>
  <tr><td align="center" nowrap>Kotlin</td><td>Kotlin 2.3.10 intégré à AGP</td></tr>
  <tr><td align="center" nowrap>compileSdk</td><td>Android 36.1</td></tr>
  <tr><td align="center" nowrap>targetSdk / minSdk</td><td>36 / 26</td></tr>
  <tr><td align="center" nowrap>NDK</td><td>29.0.14206865</td></tr>
  <tr><td align="center" nowrap>CMake</td><td>3.22.1</td></tr>
</table>

## Avancement actuel du développement

### 1.0

- Première version officielle de PELab, avec un parcours complet de la prise de vue ou de l’importation d’une image locale à son enregistrement, en passant par la retouche, le recadrage et l’aperçu.

### 0.8

- Corriger des problèmes et étendre les fonctionnalités de l’application.

#### 0.8.1

- Extension des interactions gestuelles de la page de capture dans `render-ui` et `render-core-camera`.
- Implémentation du zoom à deux doigts de 1 à 3× et de la mise au point par toucher, ainsi que de leurs composants d’interface.

#### 0.8.2

- Ajout dans `render-ui` de six formats de recadrage fixes : original, 1:1, 4:3, 3:4, 16:9 et 9:16.
- Ajout d’un masque de recadrage, d’une grille des tiers et d’un cadre déplaçable et redimensionnable proportionnellement.

#### 0.8.3

- Ajout d’un réglage de l’intensité des filtres de 0 à 100 sur les pages de capture et d’édition.

### 0.7

- Finaliser les fonctions d’édition d’image, notamment les réglages de la lumière, des couleurs et des détails.

#### 0.7.1

- Finalisation de la transmission de tous les paramètres d’image du SDK Java vers le Native Renderer et l’Image Pass via JNI.

#### 0.7.2

- Implémentation des réglages de luminosité, de contraste, d’exposition, de hautes lumières et d’ombres dans `render-sdk`.

#### 0.7.3

- Implémentation des réglages de température de couleur, de teinte, de saturation et de vibrance dans `render-sdk`.

#### 0.7.4

- Implémentation des réglages de grain et de vignettage dans `render-sdk`.

#### 0.7.5

- Connexion de l’interface de réglage d’image dans `render-ui` et finalisation de la chaîne de réglage de tous les paramètres.

### 0.6

- Finaliser l’interface utilisateur de base des pages d’accueil, de capture, d’édition et de prévisualisation avant enregistrement.

#### 0.6.1

- Uniformisation dans `render-ui` du contrat de données relatif à la source et au chemin des images entre les pages.

#### 0.6.2

- Ajout dans `render-ui` d’une interface de panneau réutilisable servant de composant de base pour les panneaux de l’application.

#### 0.6.3

- Refactorisation de l’interface utilisateur de la page d’accueil dans `app`.

#### 0.6.4

- Refactorisation de l’interface utilisateur de la page de capture dans `render-ui`.

#### 0.6.5

- Refactorisation de l’interface utilisateur de la page d’édition dans `render-ui`.
- Ajout dans `render-core-material` d’une analyse unifiée des configurations de ressources.
- Refactorisation de la structure du panneau réutilisable afin de prendre en charge les nouvelles exigences fonctionnelles.

#### 0.6.6

- Refactorisation de l’interface utilisateur de la page de prévisualisation avant enregistrement dans `render-ui`.

#### 0.6.7

- Uniformisation des couleurs du thème bleu foncé dans `app` et `render-ui`, avec ajout des textes en anglais, chinois simplifié et français.

### 0.5

- Ajouter la prise en charge de la capture, de l’importation et de l’enregistrement d’images dans la galerie.

#### 0.5.1

- Ajout dans `render-sdk` de la lecture du résultat de rendu actuel et de son encodage en JPEG.

#### 0.5.2

- Ajout de la fonctionnalité de capture photo dans `render-ui` et de la prévisualisation par navigation vers la page d’édition.

#### 0.5.3

- Ajout dans `render-ui` de la sélection d’une image unique via le sélecteur système.

#### 0.5.4

- Ajout dans `render-core-material` de l’importation d’images locales avec traitement de leur orientation et de leurs dimensions.

#### 0.5.5

- Finalisation dans `render-sdk` de la chaîne de rendu des textures d’entrée d’image.
- Refactorisation de `render-sdk` autour de deux modes de rendu, caméra et image, partageant une chaîne commune de post-traitement.

#### 0.5.6

- Ajout dans `render-core-material` de la fonctionnalité d’enregistrement des images.

### 0.4

- Ajouter la prise en charge de la configuration des filtres LUT.

#### 0.4.1

- Ajout dans `render-core-material` du modèle de ressource de filtre et des méthodes de chargement et de copie des ressources.

#### 0.4.2

- Ajout de la méthode `setFilter()` dans `render-sdk`.

#### 0.4.3

- Finalisation dans `render-sdk` du décodage du Bitmap LUT et de son transfert vers une Texture GLES 2D.

#### 0.4.4

- Implémentation dans `render-sdk` de la chaîne de rendu du Filter Pass.

#### 0.4.5

- Refactorisation du Native Renderer en séparant les fonctions de réglage d’image et de filtre en passes indépendantes.
- Finalisation des tests de la chaîne fonctionnelle des filtres LUT dans l’interface utilisateur du recorder.

### 0.3

- Ajouter une fonction de réglage d’image de base et mettre en œuvre une chaîne de rendu en 3 passes.

#### 0.3.1

- Ajout de `ImageParams` dans `render-sdk`.

#### 0.3.2

- Mise en place dans `render-sdk` de la chaîne permettant à la couche métier de configurer et de mettre à jour les paramètres d’image.

#### 0.3.3

- Finalisation dans `render-sdk` de la chaîne de rendu en 3 passes : OES -> buffer normalisé -> buffer de réglage de l’image -> `SurfaceView`.

#### 0.3.4

- Implémentation du réglage de la luminosité dans l’Adjustment Shader de `render-sdk`.

#### 0.3.5

- Implémentation du réglage de base de la température de couleur dans l’Adjustment Shader de `render-sdk`.

#### 0.3.6

- Ajout sur la page Capture de commandes de réglage en temps réel de la luminosité et de la température de couleur.

### 0.2

- Établir la chaîne de rendu caméra de base.

#### 0.2.1

- Centralisation de la vérification, de la demande et du traitement du résultat de l'autorisation caméra dans `render-core-permission` ;
- Ajout de `CaptureActivity` pour vérifier la barrière d'autorisation caméra et le cycle de vie élémentaire de la page.

#### 0.2.2

- Ajout dans `render-core-camera` de la détection des appareils Camera2 avant la création de la caméra ;
- ~~Ajout de `CameraErrorListener` pour transmettre à la couche métier les erreurs d'accès à la caméra, d'autorisation, de détection des appareils et de configuration.~~

#### 0.2.3

- Ajout de `Camera2Manager` dans `render-core-camera` pour créer et gérer le cycle de vie de `CameraDevice` et de `CaptureSession`.

#### 0.2.4

- Ajout d'une méthode d'initialisation à `RenderEngine` dans `render-sdk` pour créer et libérer l'environnement GL.

#### 0.2.5

- Ajout du rendu GL dans `render-sdk` pour compléter la chaîne d'aperçu de `Camera2` à `SurfaceView`.

#### 0.2.6

- Ajout sur la page Capture du basculement entre les caméras avant et arrière, avec affichage du temps par image et des FPS actuels.

#### 0.2.7

- Limitation des résolutions d’aperçu sélectionnables à 1280×720 et 1920×1080.

#### 0.2.8

- Ajout dans `render-sdk` des textures RGBA et des framebuffers correspondant aux formats portrait fixes.

#### 0.2.9

- Finalisation dans `render-sdk` de la chaîne de rendu en deux passes : OES -> framebuffer RGBA -> `SurfaceView`.

### 0.1

- Mettre en place l'architecture de base du projet et son découpage en modules.

#### 0.1.1

- Créer le projet Android et fixer les versions de la chaîne d'outils ;
- applicationId : `com.penguito.effectlab` ;
- Version minimale prise en charge : Android 8.0 (API 26).

#### 0.1.2

- Finalisation du découpage en modules du projet Android ;
- Ajout des modules Android Library `render-ui`, `render-core-camera`, `render-core-permission`, `render-core-material` et `render-sdk`.

#### 0.1.3

- Vérification de la chaîne d'appel minimale Java → JNI → C++.
- Ajout du point d'entrée Java `RenderEngine` dans `render-sdk` et chargement de `libpelab_sdk.so` ;
