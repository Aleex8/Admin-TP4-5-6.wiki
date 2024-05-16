# 1. Docker stack : Woodytoys sur Swarm

# 2. Mise en place d’une cache

# 3. CDN (Content Delivery Network)
 Dans le but d'améliorer les performances de notre site nous avons mis en place un CDN (plutôt nous faisons appel à un service de CDN).
Le CDN va servir dans le cadre de notre infrastructure à tout simplement fournir une copie de notre site statique aux serveurs de cette entreprise  répartit un peu partout géographiquement. Lorsqu'un client voudra obtenir la page cela va faire appel à notre DNS uniquement si la page web ne se trouve pas dans un serveur plus proche que le serveur hébergeur de base (nos VPS). Cela accélérera alors la procédure de fournissement de la page web au client permettant un affichage rapide du résultat et une répartition de charges.

Dans le cadre du cours nous avons été inciter à utiliser le service CDN de chez GCore (qui est gratuit). Ce CDN étant réputé pour être efficace et fiable.

## Configuration du service et intégration du système avec notre DNS


# 4. Database