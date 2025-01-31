# dAPI est un framework de développement créé et maintenu par kirosnn.

Cette API est disponible gratuitement pour une utilisation dans n'importe quel projet, qu'il soit personnel ou commercial, sans aucune attribution formelle requise. Son objectif est de rationaliser et de simplifier le processus de développement, permettant aux développeurs de se concentrer sur la création de plugins Minecraft de haute qualité sans frais supplémentaires inutiles.

Un wiki détaillé et convivial est disponible pour guider les utilisateurs dans l'installation, la configuration et l'utilisation avancée de l'API : https://wiki.kirosnn.fr/dapi/presentation/. Cette documentation est régulièrement mise à jour pour refléter les dernières fonctionnalités et améliorations.

Bien que l'attribution ne soit pas obligatoire, je vous demande de bien vouloir me créditer ou de m'informer si vous choisissez de réutiliser ou de redistribuer le code de cette API.

Ce projet est publié sur GitHub en open-source.

Merci d'avoir envisagé d'utiliser dAPI dans le cadre de votre projet. J'ai hâte de voir ce que vous construisez !


***

**Notre Discord :** https://discord.gg/5DYWtmYYv4

***
**Installation avec Gradle :** 
```
plugins {
    id 'com.github.johnrengelman.shadow' version '8.1.1' // Plugin Shadow
}

maven { 
    url = "https://jitpack.io"
}

dependencies {
    implementation 'com.github.kirosnn:dAPI:VERSION'
}

tasks.shadowJar {
    archiveClassifier.set('')
    mergeServiceFiles()
}
```