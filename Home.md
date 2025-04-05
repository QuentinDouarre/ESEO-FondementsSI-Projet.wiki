```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'neutral' } }%%
flowchart TD
  subgraph legend["Légende"]
    subgraph legend_difficulte["Difficulté"]
        leg_facile["Facile"]
        leg_facile:::Facile
    end
    subgraph legend_fork[" "]
        direction TB
        leg_fork_txt["Pour faire l'action suivante, toutes les actions précédentes doivent être faites"]
        shape_fork@{ shape: fork, label: "dddddd", forkWidth: 100 }
        leg_fork_txt@{shape: text}
    end
    legend_difficulte ~~~ legend_fork
  end
  subgraph s1["Travaux déjà réalisés"]
    n1["Installer VirtualBox"] --> n2["Créer une machine virtuelle sous Debian accessible en SSH"]
    n2 --> n3["Créer un cluster Docker Swarm"]
    n3 --> n4["Créer un serveur web"]
    n4 --> n5["Mettre en place un reverse proxy"]
    n1:::Facile
    n2:::Facile
    n3:::Facile
    n4:::Facile
    n5:::Facile
  end
  subgraph s2["Sous-réseau"]
    n8["Définir un sous-réseau"] --> n9["Affecter le sous-réseau"]
    n8:::Facile
    n9:::Facile
  end
  subgraph s3["Firewall"]
    n10["Créer une machine virtuelle pare-feu"] --> n11["Faire passer tout le trafic par le pare-feu"]
   end
  subgraph s4["Bastion SSH"]
    n12["Définir ce qu'est un bastion SSH"] --> n13["Installer un bastion SSH"]
  end
  subgraph s5["Sous-réseau de management"]
    n14["Définir un sous-réseau"] --> n15["Affecter le sous-réseau"]
    n15 --> n16["Autoriser les connexions SSH uniquement sur l'IP de management"]
    n15 --> n17["Vérifier que le cluster Docker Swarm n'utilise pas le réseau de management"]
    n14:::Facile
    n15:::Facile
    n25 ~~~ n14
    class n25 disable;
  end
  subgraph s6["IPAM"]
    n23@{shape: sm-circ }
    n23 --> n18["Désactiver le DHCP sur tous les réseaux"] 
    n23 --> n19["Installer un outil IPAM"]
    n18 --> n20["Affecter une IP fixe à chaque machine virtuelle pour chaque réseau"]
    n21["Remplir l'IPAM"]
    n19 --> n22@{ shape: fork }
    n20 --> n22
    n22 --> n21
  end
  s1 --> s2
  s2 --> s3
  s2 --> s4
  s2 --> s5
  s5 --> s6

  s4 --> n24@{shape: fork }
  s5 --> n24
  n24 --> n6["Configurer le bastion SSH pour utiliser le réseau de management"]

  classDef disable display:none;
  classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
  classDef Aqua stroke-width:1px, stroke-dasharray:none, stroke:#46EDC8, fill:#DEFFF8, color:#378E7A
  classDef Sky stroke-width:1px, stroke-dasharray:none, stroke:#374D7C, fill:#E2EBFF, color:#374D7C
  classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236
  classDef Ash stroke-width:1px, stroke-dasharray:none, stroke:#999999, fill:#EEEEEE, color:#000000
  classDef Facile stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF

```