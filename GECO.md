GECO est une interface web d’analyse et de comparaison de fichiers GEST.

Les ministères utilisateurs sont :

    Justice
    Finances
    Culture
    PM
    Intérieur

Les ministères suivants ont également évalué l'outil :

    Ministères sociaux. ILs ont finalement retenus un outil similaire produit par le CISIRH entre autre pour disposer du même outil que le CISIRH.

L’interface est compatible avec les navigateurs les plus courants : Internet Exlorer, Edge, Firefox et Chrome.

Un fichier de suivi Excel associé permet d'assurer l'historisation des cas traités et des faux écarts.

Aperçu de l'outil : [Présentation du 10 mai 2017 par le ministère de la Justice.pdf](https://github.com/DISIC/sirh-paye-GEST-compar/blob/master/GECO-MJ_pr%C3%A9sentation_v1.0_2017-05-10.pdf)

[Dispositif et fichier de suivi associé à l'outil](https://github.com/DISIC/sirh-paye-GEST-compar/wiki/Geco-fichier-de-suivi-des-ecarts-associe-a-la-detection-geco)

Conseils pour installer l'outil : L'outil est développé en PHP et il nécessite une installation très simple sur un serveur web. Aucune base de données n’est nécessaire.

[GECO-MJ_DINSIC_Présentation_technique__V1.0_2017-05-10.pptx](https://github.com/DISIC/sirh-paye-GEST-compar/blob/master/GECO-MJ_DINSIC_Pr%C3%A9sentation_technique__V1.0_2017-05-10.pptx)

Code de l'outil :

Cette version permet de ne pas afficher les alertes "développeur"
[geco-2018-01-23.zip](https://github.com/DISIC/sirh-paye-GEST-compar/blob/master/GECO-v2018-01-23.zip)

Fichier de paramétrage de l'outil déjà présents dans le zip du code (à modifier par l'administrateur du système) : vars.php vars.php Les valeurs de paramétrage des mouvements peuvent être modifiées dans le fichier VARS.PHP :

    les noms des 2 SI sources ($SI1, $SI2)
    les valeurs par défaut pour comparaison exacte ($exact 0 ou 1) et l'affichage de toutes les erreurs ($all 0 ou 1)
    l'OS du serveur ($os_serveur windows ou unix)
    l'adresse de l'hôte par defaut $http_host

Pour fonctionner correctement, l'administrateur du système doit donner aux sous-répertoires upload et share de l'application des droits en création de répertoire et lecture-écriture de fichiers.

Pour pouvoir traiter des fichiers de taille supérieure à 2Mo, il suffit de modifier le fichier php.ini et définir la valeur upload_max_filesize à 100 Mo et le paramètre post_max_size à 100 Mo par exemple.

Pour éviter l'affichage de message d'avertissement, modifier le paramètre de rapport d'erreur comme suit : error_reporting = E_ALL & ~E_NOTICE

Anciennes versions de l'outil :

Les évolutions depuis la première version présentée en interministériel en mai 2017 :

    Présentation des options de filtrage simplifiée
    Gestion des filtres ajoutée
    Un nouveau paramètre TabFilter (dans le fichier de paramétrage) qui permet de proposer la possibilité de filtrer ou pas les résultats
    Analyse de fichiers gest volumineux
    Exportation Excel
    Recherche par nom ou NIR
    Ajout d'un titre au fichier de partage
    Le système de répertoire ne se base plus sur l'adresse IP car cela ne fonctionnait pas sur les serveurs DHCP l'adresse IP n'étant pas fixe. Pour contourner, un ID unique est généré à la première connexion et stocké dans les cookies.
    Le système efface automatiquement les fichiers partagés générés depuis plus de 90 jours

! Attention le fichier var.php ayant été modifié pour corriger un problème d'accents dans les libellés des mouvements, il est nécessaire de mettre à jour les paramètres de ce fichier (noms des SI, répertoire racine, etc...)
geco_2017-11-07.zip
geco_2017-06-19.zip
geco_2017-06-13.zip

Version implémenté et testé par le ministère de la Justice - présenté en interministériel le 10-05-2017
geco_v1.1_2017-05-10.zip
