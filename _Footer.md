
***

# Schéma du projet

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'neutral', "flowchart": { "curve": "linear" } }%%
flowchart TD
  subgraph legend["Légende"]
  direction TB
    subgraph legend_difficulte["Difficulté"]
        leg_facile["Facile"]:::Facile
        leg_moyen["Moyen"]:::Moyen
        leg_difficile["Difficile"]:::Difficile
    end
    subgraph legend_fork[" "]
        direction TB
        leg_fork_txt["Pour faire l'action suivante, toutes les actions précédentes doivent être faites"]:::BlackText
        shape_fork@{ shape: fork }
        leg_fork_txt@{shape: text}
    end
    subgraph legend_start[" "]
        direction TB
        leg_start_txt["Point de départ de la partie"]:::BlackText
        shape_start@{shape: sm-circ }
        leg_start_txt@{shape: text}
    end
    legend_difficulte ~~~ legend_fork
    legend_fork ~~~ legend_start
  end
  subgraph s1["Travaux déjà réalisés"]
    n1["Installer VirtualBox"]:::Facile --> n2["Créer une machine virtuelle sous Debian accessible en SSH"]:::Facile
    n2 --> n3["Créer un cluster Docker Swarm"]:::Facile
    n3 --> n4["Créer un serveur web"]:::Facile
    n4 --> n5["Mettre en place un reverse proxy"]:::Facile
    n5 --> n41["Avoir 2 machines dans le cluster Swarm"]:::Facile
    n41 --> n45["Tester la bascule des services Swarm"]:::Facile


    %%click n1 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Installer-VirtualBox"
    %%click n2 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Cr%C3%A9er-une-machine-virtuelle-sous-Debian-accessible-en-SSH"
    %%click n3 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Cr%C3%A9er-un-cluster-Docker-Swarm"
    %%click n4 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Cr%C3%A9er-un-serveur-web"
    %%click n5 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Mettre-en-place-un-reverse-proxy"
    %%click n41 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Avoir-2-machines-dans-le-cluster-Swarm"
    %%click n45 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Tester-la-bascule-des-services-Swarm"
  end
  subgraph s2["Sous-réseau de service"]
    n8["Définir un sous-réseau"]:::Facile --> n9["Affecter le sous-réseau"]:::Facile

    click n8 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/D%C3%A9finir-un-sous%E2%80%90r%C3%A9seau"
    click n9 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Affecter-le-sous%E2%80%90r%C3%A9seau"
  end
  subgraph s3["Firewall"]
    n10["Créer une machine virtuelle pare-feu"]:::Difficile --> n11["Faire passer tout le trafic par le pare-feu"]:::Moyen

    click n10 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Cr%C3%A9er-une-machine-virtuelle-pare%E2%80%90feu"
    click n11 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Faire-passer-tout-le-trafic-par-le-pare%E2%80%90feu"
  end
  subgraph s4["Bastion SSH"]
    n12["Définir ce qu'est un bastion SSH"]:::Facile --> n13["Installer un bastion SSH"]:::Difficile

    click n12 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/D%C3%A9finir-ce-qu'est-un-bastion-SSH"
    click n13 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Installer-un-bastion-SSH"
  end
  subgraph s5["Sous-réseau de management"]
    n14["Définir un sous-réseau"]:::Facile --> n15["Affecter le sous-réseau"]:::Facile
    n15 --> n16["Autoriser les connexions SSH uniquement sur l'IP de management"]:::Facile
    n15 --> n17["Vérifier que le cluster Docker Swarm n'utilise pas le réseau de management"]:::Moyen
    n25:::disable ~~~ n14

    click n14 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/D%C3%A9finir-un-sous%E2%80%90r%C3%A9seau-de-management"
    click n15 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Affecter-le-sous%E2%80%90r%C3%A9seau-de-management"
    click n16 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Autoriser-les-connexions-SSH-uniquement-sur-l'IP-de-management"
    click n17 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/V%C3%A9rifier-que-le-cluster-Docker-Swarm-n'utilise-pas-le-r%C3%A9seau-de-management"
  end
  subgraph s6["IPAM"]
    n23@{shape: sm-circ }
    n23 --> n18["Désactiver le DHCP sur le réseau de management"]:::Facile
    n23 --> n19["Installer un outil IPAM"]:::Moyen
    n18 --> n20["Affecter une IP fixe à chaque machine virtuelle pour chaque réseau"]
    n21["Remplir l'IPAM"]:::Facile
    n19 --> n22@{ shape: fork }
    n20["Affecter une IP fixe à chaque machine virtuelle pour le réseau de management"]:::Facile --> n22
    n22 --> n21

    click n18 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/D%C3%A9sactiver-le-DHCP-sur-le-r%C3%A9seau-de-management"
    click n19 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Installer-un-outil-IPAM"
    click n20 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Affecter-une-IP-fixe-%C3%A0-chaque-machine-virtuelle-pour-chaque-r%C3%A9seau"
    click n21 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Remplir-l'IPAM"
  end
  subgraph s7["DHCP réseau de service"]
    n44["Expliquer ce qu'est le DHCP"]:::Facile --> n26
    n26["Créer une nouvelle machine virtuelle avec une IP fixe"]:::Facile --> n27["Installer et configurer un serveur DHCP"]:::Difficile
    n27 --> n28["Configurer le réseau pour utiliser le serveur DHCP"]:::Facile

    click n44 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Expliquer-ce-qu'est-le-DHCP"
    click n26 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Cr%C3%A9er-une-nouvelle-machine-virtuelle-avec-une-IP-fixe"
    click n27 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Installer-et-configurer-un-serveur-DHCP"
    click n28 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Configurer-le-r%C3%A9seau-pour-utiliser-le-serveur-DHCP"
  end
  subgraph s8["Docker Swarm et Traefik"]
    n36@{shape: sm-circ}
    n36 --> n31["Exécuter 2 applications web"]:::Facile
    n36 --> n34["Mise en place d'un healthcheck"]:::Facile
    n36 --> n35["Limitation des ressources disponibles"]:::Facile
    n36 --> n37["Créer une image personnalisée"]:::Facile
    n37 --> n38["Mettre en ligne l'image sur Docker Hub et l'exécuter"]:::Facile
    n38 --> n39@{shape: fork}
    n32 --> n39
    n39 --> n40["Image personnalisée accessible sur un 3e chemin"]:::Facile

    n36 --> n30["Page erreur 404"]:::Difficile
    n31 --> n32["1 chemin par site"]:::Moyen
    n31 --> n42["Créer une image personnalisée par application web"]:::Moyen
    n36 --> n46["Mettre en place du Rate limiting"]:::Facile
    n36 --> n47["Authentification basique"]:::Moyen
    %%n36 --> n48["Header de sécurité"]
    n36 --> n49["Compression gzip"]:::Facile
    n36 --> n50["Ordre de démarrage"]
    n36 --> n51["Sticky session"]
    n36 --> n52["Multi-stage build"]
    n37 --> n53["Injection de secret"]:::Moyen
    n36 --> n54["Circuit breaker"]

    click n31 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Ex%C3%A9cuter-2-applications-web"
    click n34 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Mise-en-place-d'un-healthcheck"
    click n35 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Limitation-des-ressources-disponibles"
    click n37 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Cr%C3%A9er-une-image-personnalis%C3%A9e"
    click n38 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Mettre-en-ligne-l'image-sur-Docker-Hub-et-l'ex%C3%A9cuter"
    click n40 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Image-personnalis%C3%A9e-accessible-sur-un-3e-chemin"
    click n30 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Page-erreur-404"
    click n32 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/1-chemin-par-site"
    click n42 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Cr%C3%A9er-une-image-personnalis%C3%A9e-par-application-web"
    click n47 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Authentification-basique"
    click n46 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Mettre-en-place-du-rate-limiting"
    click n49 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Compression-gzip"
    click n53 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Injection-de-secret"
  end
  s1 --> s2
  s2 --> s3
  s2 --> s4
  s2 --> s5
  s5 --> s6
  s2 --> s7
  s1 --> s8

  s4 --> n24@{shape: fork }
  s5 --> n24
  n24 --> n6["Configurer le bastion SSH pour utiliser le réseau de management"]:::Moyen

  click n6 "https://github.com/QuentinDouarre/ESEO-FondementsSI-Projet/wiki/Configurer-le-bastion-SSH-pour-utiliser-le-r%C3%A9seau-de-management"

  classDef disable display:none;
  classDef BlackText color:#000000;

  classDef Facile stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF, text-decoration-color: #27654A;
  classDef Moyen stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#FB923C, color:#FFFFFF, text-decoration-color: #FB923C;
  classDef Difficile stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#F87171, color:#FFFFFF, text-decoration-color: #F87171;

  style legend fill:#fcfcfccc, color:#000000
  style legend_difficulte fill:#fcfcfc40, color:#000000
  style legend_fork fill:#fcfcfc40, color:#000000
  style legend_start fill:#fcfcfc40, color:#000000
  style s1 fill:#fcfcfccc, color:#000000
  style s2 fill:#fcfcfccc, color:#000000
  style s3 fill:#fcfcfccc, color:#000000
  style s4 fill:#fcfcfccc, color:#000000
  style s5 fill:#fcfcfccc, color:#000000
  style s6 fill:#fcfcfccc, color:#000000
  style s7 fill:#fcfcfccc, color:#000000
  style s8 fill:#fcfcfccc, color:#000000
```