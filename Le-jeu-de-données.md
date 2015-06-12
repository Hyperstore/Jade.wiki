# Le jeu de données
Ce tutoriel a pour fin une mise en pratique sommaire de JADE.
# JSON
Le format JSON est de fait un format simple. Dédié à l’échange d’information, il se base sur un couple, commun et éprouvé en informatique, la clef valeur.

Cette simplicité accompagnée de l’adoption massive de JavaScript l’a popularisée. Mais elle a bien entendu un prix, le format JSON est fade.
 
Une initiative JSON Schema a émergé ambitionnant a minima de lister les ingrédients a priori mis dans un document. Mais aujourd’hui, d’autres perspectives sont permises.
# JSON AS DOMAIN
Le projet JADE (JSON AS DOMAIN) a pour ambition d’assaisonner le format JSON. La fin est de dépasser le cadre simple d’une schématisation des données, déjà répondu par JSON Schema.

Le projet JADE prétend offrir la possibilité de définir un langage. Les documents JSON seront des pages de livres écrits dans ce langage.
#HISTORIQUE
Le projet JADE est une déclinaison JavaScript du projet Hyperstore. Ce projet dote l’environnement  Microsoft d’une plateforme de modélisation de nouvelle génération. Cette qualification est motivée par les faits suivants :
+    Si Microsoft délivre bien des outils permettant la définition de DSL (Domain Specific Language) et leur manipulation (Génération de code…), ces derniers sont dédiés à leur logiciel de développement Visual Studio et ne sont pas enclins à des mécaniques collaboratives
+    Hyperstore est basé sur un hypergraphe et il suit le gabarit d’architecture CQRS (Command Query Responsability Segregation)

#PERSPECTIVES
Si JADE est introduit via l’amour qu’elle porte au format JSON, elle est polygame. En effet, le format JSON n’est qu’un format de données, JADE quant à elle est avant tout une implémentation JavaScript d’une boite à outils aidant la définition de langages (DSL).
#INSTALLATION
JADE est actuellement disponible à partir d’un package node.js

    npm install hyperstore

Le reste du document tirera partie de ce dernier pour présenter des extraits de code mettant en pratique JADE.
#MISE EN ROUTE
JADE s’appuie sur une poignée de concepts : 
+    Magasin de données (Store)
+    Schéma (Schema)
+    Domaine (Domain) Ensemble de données respectant un schéma particulier

##Le magasin de données
Le magasin de données dit Store est un tableau en mémoire chargeant les schémas de données et les données les respectant.

    var store = new hyperstore.Store();

Un magasin de données permet le chargement de schémas de données et de données les respectant.
Le chargement d’un schéma passe par l’appel à la méthode `loadSchema`.

    var _schema = {
        id: "MySchema", // [required] schema unique identifier
        Application: {
            properties: {
                name: "string"
            },
            references: {
                Data: {
                    end: "Configuration",
                    kind: "1=>1"
                },
            }
        },
        Configuration: {
            properties : {
                property1 : { type: "string" }
            }
        }
    };
    var _schema = store.loadSchema(_schema);

Le chargement de données respectant ce schéma se fait via l’appel à la méthode `createDomain`### .