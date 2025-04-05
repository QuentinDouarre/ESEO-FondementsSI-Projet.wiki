```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'neutral' } }%%
flowchart TD
 subgraph s1["Travaux réalisés lors des TP"]
        n1["Installer VirtualBox"]
        n2["Créer une machine virtuelle sous Debian accessible en SSH"]
        n3["Créer un cluster Docker Swarm"]
        n4["Créer un serveur web"]
        n5["Mettre en place un reverse proxy"]
  end
 subgraph s2["Sous-réseau"]
        n8["Définir un sous-réseau"]
        n9["Affecter le sous-réseau"]
  end
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n8
    n8 --> n9
    n9 --> n10["Créer une machine virtuelle pare-feu"]
    n10 --> n11["d"]
     n1:::Pine
     n2:::Pine
     n3:::Pine
     n4:::Pine
     n5:::Pine
     n5:::Pine
     n8:::Pine
     n9:::Pine
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Aqua stroke-width:1px, stroke-dasharray:none, stroke:#46EDC8, fill:#DEFFF8, color:#378E7A
    classDef Sky stroke-width:1px, stroke-dasharray:none, stroke:#374D7C, fill:#E2EBFF, color:#374D7C
    classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236
    classDef Ash stroke-width:1px, stroke-dasharray:none, stroke:#999999, fill:#EEEEEE, color:#000000
    classDef Pine stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF

```