Bienvenue dans le Wiki d'Analyse !
<p align="justify">
Vous trouverez ci-dessous des liens vers les téléchargements des installateurs d'Analyse. Prenez bien sûr celui qui correspond à votre système d'exploitation ! Vous trouverez également un lien vers l'aide en ligne ainsi que des petites vidéos qui pourront vous aider pour bien démarrer avec Analyse. La dernière rubrique regroupe des questions fréquemment posées.
</p>

## Installateurs

<b><u><i>Remarque pour l'installation sur MacOSX :</i></u></b>
<p align="justify">
Pour pouvoir installer Analyse, il vous faudra peut-être désactiver GateKeeper avec cette ligne de commande, lancée dans un terminal, <b>AVANT</b> de monter l'image disque :</p>
<p align="center">
  sudo spctl --master-disable
</p>

Puis exécuter cette commande une fois l'image montée :
<p align="center">
  sudo xattr -d com.apple.quarantine OSXIntelStartAnalyseInstaller.dmg
  sudo xattr -r -d com.apple.quarantine /Volumes/OSX_Analyse_Installer/startAnalyseInstaller.app
</p>

Et enfin, une fois l'installation terminée, vous pouvez réactiver GateKeeper :
<p align="center">
  sudo spctl --master-enable
</p>

Voici la liste des installateurs :

* [MacOSX](http://www.laps.univ-mrs.fr/buloup/documents/OSXIntelStartAnalyseInstaller.dmg)
* [Windows 64bits](http://www.laps.univ-mrs.fr/buloup/documents/WINDOWS64StartAnalyseInstaller.zip)
* [Linux 64bits](http://www.laps.univ-mrs.fr/buloup/documents/LINUXgtkStartAnalyseInstaller.tar) (lancer l'installateur dans un terminal)

## Aide en ligne : cliquez sur [ce lien](http://node37960-infobul.mircloud.host/analyseHelp/application)


## Vidéos :

* [Installer Analyse - 1'03''](http://www.laps.univ-mrs.fr/buloup/documents/AnalyseInstaller.mov)
* [Démarrage rapide - 6'16''](http://www.laps.univ-mrs.fr/buloup/documents/Quickstart.mov)
* [Création d'un graphe XY - 1'32''](http://www.laps.univ-mrs.fr/buloup/documents/CreateXYChart.mp4)
* [Création d'une fonction - 2'50''](http://www.laps.univ-mrs.fr/buloup/documents/CreateFunction.mp4)
* [Importations multiples de sujets - 1'46''](http://www.laps.univ-mrs.fr/buloup/documents/MultipleSubjectsImport.mov)
* [Traitement sur un ensemble de sujets - 0'53''](http://www.laps.univ-mrs.fr/buloup/documents/ProcessBatchMode.mov)
* [Modification d'un traitement ou d'un graphe existant - 1'41''](http://www.laps.univ-mrs.fr/buloup/documents/Refactoring.mov)

<b>Questions fréquentes :</b>

* [Qu'est-ce que Analyse ?](#quest-ce-que-analyse-)
* [Si je ne sais pas programmer en Matlab, ai-je un intérêt à utiliser Analyse ?](#si-je-ne-sais-pas-programmer-en-matlab-ai-je-un-intérêt-à-utiliser-analyse-)
* [Si je sais programmer en Matlab, ai-je un intérêt à utiliser Analyse ?](#si-je-sais-programmer-en-matlab-ai-je-un-intérêt-à-utiliser-analyse-)
* [Où dois-je installer Analyse et comment puis-je organiser mon travail ?](#où-dois-je-installer-analyse-et-comment-puis-je-organiser-mon-travail-)
* [Si Analyse ne démarre plus, que dois-je faire pour retrouver une version fonctionnelle tout en conservant mon travail ?](#si-analyse-ne-démarre-plus-que-dois-je-faire-pour-retrouver-une-version-fonctionnelle-tout-en-conservant-mon-travail-)
* [Pourquoi ne puis-je pas modifier les fonctions de la librairie ?](#pourquoi-ne-puis-je-pas-modifier-les-fonctions-de-la-librairie-)
* [Comment créer mes propres fonctions ?](#comment-créer-mes-propres-fonctions-)
* [Si je dois réinstaller Analyse, comment puis-je récupérer ma librairie de fonctions ?](#si-je-dois-réinstaller-analyse-comment-puis-je-récupérer-ma-librairie-dextension-de-fonctions-)
* [Comment supprimer Analyse de mon ordinateur ?](#comment-supprimer-analyse-de-mon-ordinateur-)
* [Comment créer un ticket ?](#comment-créer-un-ticket-)

### Qu'est-ce que Analyse ?
<p align="justify">Analyse est un logiciel de traitement de série temporelle 2D. Il vous permet de lire des données issues de divers systèmes d'acquisition. Il vous permet également de les visualiser, bien sûr de les traiter mais aussi d'exporter les données traitées. Il s'appuie sur un moteur mathématique tel que Matlab ou Octave et sur la librairie graphique multiplateforme SWT/JFace. Analyse est extensible aussi bien en importation de fichier de données qu'en traitement et qu'en exportation de données. Vous pouvez allez voir la présentation dans l'aide en <a href="http://node37960-infobul.mircloud.host/analyseHelp/application">ligne</a> pour plus d'informations.</p>

### Si je ne sais pas programmer en Matlab, ai-je un intérêt à utiliser Analyse ?
<p align="justify">Si vous avez besoin de faire du traitement de données et que vous ne voulez pas entendre parler de Matlab, Octave, Scilab ou autres ; Analyse est clairement fait pour vous : vous profiterez d'une interface graphique agréable et d'une bibliothèque de fonctions maintenues. Si vous ne connaissez pas Matlab et que vous devez vous lancer dans le traitement programmé de données, Analyse peut être un outil qui répondra à vos besoins et qui pourra vous aider à aborder Matlab en douceur. Mais si vous ne faites pas de traitement de données, Analyse ne peut rien pour vous !</p>

### Si je sais programmer en Matlab, ai-je un intérêt à utiliser Analyse ?
<p align="justify">Tout dépend de ce que vous avez déjà fait et de ce que vous envisagez de faire avec Matlab (ou Octave). Si vous êtes un programmeur Matlab chevronné, si vous avez programmé quasiment tous vos traitements habituels et que vous avez déjà la possibilité d'inspecter et de traiter vos données en batterie ; vous n'avez probablement pas d'intérêts à utiliser Analyse, sauf peut-être par curiosité. Si vous n'en êtes pas encore à ce point mais que vous envisagez d'y arriver, dans ce cas je vous encourage à jeter un oeil à ce logiciel qui vous donnera, je l'espère, quelques idées. Si vous êtes un programmeur Matlab occasionnel et que vous n'envisagez pas d'aller plus loin, Analyse est peut-être fait pour vous : il vous permettra, d'une part, de profiter d'une interface graphique agréable et d'une bibliothèque de fonctions maintenues tout en vous laissant, d'autre part, la possibilité de créer vos propres fonctions d'analyse de données.</p>

### Où dois-je installer Analyse et comment puis-je organiser mon travail ?
<p align="justify">Analyse doit être installé dans un répertoire où vous avez tous les droits d'accès. Un bon choix est, par exemple, dans un dossier de votre répertoire utilisateur. Mais pour fonctionner, Analyse a besoin d'un ou plusieurs autres répertoires. Ces répertoires sont appelés répertoires de travail. Il sont différents de celui de l'installation d'Analyse : ils contiennent toutes les expériences, tous les fichiers de données, bref tous les documents relatifs à l'analyse des données de toutes ou partie de vos expériences. A ce niveau c'est à vous de choisir. Soit vous préférez avoir un seul répertoire de travail dans lequel seront présentes toutes vos expériences en cours d'analyse, soit vous préférez séparer vos expériences et vous aurez alors plusieurs répertoires de travail, un répertoire par expérience ou un répertoire par thème expérimental par exemple.</p>

### Si Analyse ne démarre plus, que dois-je faire pour retrouver une version fonctionnelle tout en conservant mon travail ?
<p align="justify">Comme le répertoire d'installation d'Analyse et le (ou les) répertoire(s) de travail est (sont) séparé(s), il est assez facile, dans ce cas, de retrouver une version fonctionnelle. Tout en conservant le (ou les) répertoire(s) de travail, il vous suffit de supprimer Analyse, de le réinstaller et, au démarrage d'Analyse, de faire pointer le répertoire de travail de démarrage au bon endroit.</p>

### Pourquoi ne puis-je pas modifier les fonctions de la librairie ?
<p align="justify">Par défaut, la bibliothèque standard d'Analyse n'est pas modifiable. C'est dans un soucis pratique que nous avons choisi cela : si l'utilisateur pouvait modifier ou créer des fonctions dans cette bibliothèque comme bon lui semble, il deviendrait difficile voire impossible d'assurer un support, une maintenance correcte. Si une fonction de la bibliothèque standard comporte un bogue ou nécessite une amélioration, merci de créer un ticket par l'intermédiaire de ce Wiki.

### Comment créer mes propres fonctions ?
<p align="justify">Il vous est malgré tout et heureusement possible de créer vos propres fonctions. Celles-ci font partie de la librairie étendue et vous avez totalement la main dessus : c'est à vous de les tester, de les déboguer. Et si vous pensez qu'elles pourraient être utiles à la communauté, n'hésitez pas à faire une proposition pour les intégrer dans la bibliothèque standard, toujours par l'intermédiaire de ce wiki. Pour plus d'informations, regardez cette <a href="http://www.laps.univ-mrs.fr/buloup/documents/CreateFunction.mp4">vidéo</a> ou suivez ce <a href="http://node37960-infobul.mircloud.host/analyseHelp/application?startTopic=functions.html">lien</a>.</p>

### Si je dois réinstaller Analyse, comment puis-je récupérer ma librairie d'extension de fonctions ?
<p align="justify">Il existe un fichier XML, un répertoire et son contenu à conserver pour mener à bien cette opération. Le fichier XML se nomme '''''extendedLibrary.xml''''' et se situe dans le répertoire racine d'Analyse (le répertoire où vous avez installé Analyse). Le répertoire se nomme '''''extendedLibrary''''' et se situe dans le répertoire '''''matlabscripts''''' du répertoire racine de Analyse. Il vous faut donc sauvegarder tout ceci avant toutes choses. Vous supprimez ensuite Analyse et vous le réinstallez. Vous déplacez les données sauvegardées (le fichier XML, le répertoire et tout son contenu) au même endroit de la nouvelle installation : le répertoire racine et le répertoire '''''matlabscripts'''''.</p>

### Comment supprimer Analyse de mon ordinateur ?
<p align="justify">Supprimez tout simplement le répertoire qui contient Analyse. Si vous avez des répertoires de travail, n'oubliez pas non plus de les mettre à la corbeille.</p>

### Comment créer un ticket ?
<p align="justify">Si vous avez un problème avec Analyse vous pouvez créer un ticket pour le décrire. Pour ce faire, il vous suffit de cliquer sur l'onglet <b>Issue</b> en haut à gauche de cette page puis de cliquer sur le bouton <b>New Issue</b>. Une nouvelle page fait alors apparaître un formulaire vous permettant de décrire votre problème : décrivez le le plus précisément possible.</p>