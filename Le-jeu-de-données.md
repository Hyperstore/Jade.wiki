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

Le chargement de données respectant ce schéma se fait via l’appel à la méthode `createDomain`.

    var domain = store.createDomain("MyDomain", schema, {
        "name" : "MyApplication"
     });

##La définition d’un schéma
La définition d’un schéma de données revient à la saisie d’un document JSON particulier.

JADE appuie la définition d’un schéma de données sur le modèle entité-association.

Le schéma présenté ci-dessus est constitué de deux entités : Application et Configuration.
La première entité est dite entité racine. 

Pour définir les propriétés d’une entité ou d’une association, il faut utiliser les clefs *properties* et *references*.

Une propriété est un couple clef valeur. La clef est le nom de la propriété, la valeur est son type.
Par défaut, JADE supporte les types suivants : string, boolean, number. Mais ce n’est pas une liste finie, l’utilisateur peut définir ses propres types.

Une entité peut référencer une autre entité. Pour se faire, elle doit définir dans la valeur de la clef *references*, un ensemble d’informations. A minima, elle doit déclarer vers quelle entité pointe la référence (*end*), et sa cardinalité (*kind*).
Définir une référence déclare implicitement une association.
Une définition explicite est possible, elle permet d’ajouter à l’association des propriétés ou des contraintes.

    var _schema = {
        id: "MySchema", // [required] schema unique identifier
        Application: {
            properties: {
                name: "string"
            },
            references: {
                configuration: {
                    name : "ApplicationHasConfiguration",
                    end : "Configuration",
                    kind : "1=>1",
                },
            }
        },
        Configuration: {
            properties : {
                property1 : "string"
            }
        },
        ApplicationHasConfiguration : {
            source : "Application",
            end : "Configuration",
            kind : "1=>1",
            properties: {
                property1: "string"
            },
        }
    };

La saisie d’une cardinalité pour une référence s’appuie sur une syntaxe précise : xYz où x est la cardinalité de la source (1 ou *), Y la nature de la référence (Une agrégation - ou une composition = à l’instar de ce que propose un diagramme de classes) et z est la cardinalité de la destination.

Ainsi `1=>1` se traduit dans notre exemple par une instance de l’entité Application est composée d’une instance de l’entité Configuration.
###Les contraintes
Même si JADE se veut vulgarisatrice, un langage ne se réduit pas à un alphabet. Si dans le cadre de ce document, le schéma d’un domaine est présenté via la saisie d’un document JSON. Cela est réducteur, JADE accompagne cette saisie par l’utilisation de JavaScript.

Il est ainsi possible d’associer à une entité des comportements et spécialement des contraintes. Par ce biais, il est alors possible de dépasser le cadre d’un vocabulaire pour atteindre celui d’une grammaire.

Les contraintes seront présentées dans un autre document.
##La définition d’un domaine
Si un domaine peut être définit au fil des interactions, il peut également être chargé par bloc de données. Pour se faire, il faudra utiliser la méthode `loadFromJson`.

    var domain = store.createDomain("MyDomain", schema);
    var array = domain.loadFromJson({
        "name" : "MyApplication1",
        configuration : { property1: "value2" }
    });

Au niveau des interactions avec un domaine, celle-ci peuvent être de différents ordres :
+    création d’une entité

`domain.create("Configuration")`
+    modification d’une entité, il suffit de modifier ses propriétés

`configuration.property1 = "value3";`
+    suppression d’une entité

`domain.remove(configuration.getId());`

##Quoi d'autre
JADE propose de nombreuses autres fonctionnalités telles que des mécaniques de session, d’extensions de domaines, de références entre domaines…
###Les sessions
Les sessions permettent de définir un set d’instructions annulables.

Si avant la fermeture d’une session, le développeur ne fait pas un appel explicite à la méthode `acceptChanges`, les instructions exécutées au sein de la session seront annulées.

    var session = store.beginSession(); // Create an (optional) explicit atomic session
    try {
        var configuration = domain.create("Configuration");
        configuration.property1 = "value2";
        // Commit the instructions executed from the beginning (beginSession).
        session.acceptChanges(); 
    }
    finally {
        session.close(); // All changes are validated and events are raised
    }

#MISE EN ACTION
La suite de ce document va présenter une mise en action exemple de JADE.

L’idée est de produire un langage simple de description de données. Le modèle entité association va donc être repris.
La fin est de permettre la description d’un set de donnée structurée.

Par la suite, cette description pourra être reprise afin de générer toute sorte d’artefacts comme un jeu de données *pertinent* ou un applicatif minimal aidant à la consultation de celui-ci.
Une donnée structurée est une entité disposant de propriétés et de références vers d’autres entités.
##Définition du schéma
Le schéma

    exports.schema = {
        id: "MyDataSchema",
        Application: {
            properties: {
                 name: "string"
            },
            references: {
                Data: {
                    end: "Data",
                    kind: "1=>1"
                },
            }
        },
        Data: {
            properties : {
                 id : { type: "string" }
            },
            references : {
                 Entities : {
                    end : "Entity",
                    kind : "1=>*"
                },
            }
        },
        Property: {
            properties : {
                name : { type: "string", isKey: true },
                type : { type: "string" },
            }
        },
        Entity: {
            properties : {
                name : { type: "string", isKey: true }
            },
            references : {
                 Properties : {
                    end : "Property",
                    kind : "1=>*"
                }
            }
        }
    }

Ce schéma permet de définir une entité de type dit simple. C’est une entité composée de propriétés de type : `string`, `number`, `boolean`.
Cela est suffisant pour l’exemple. Par la suite, ce schéma évoluera pour adresser un scope plus large de situation.

Au niveau de la définition des propriétés, une nouvelle syntaxe est présentée : `{ type: "string", isKey: true }`. Cette syntaxe permet de détailler les caractéristiques de la propriété. La syntaxe clef valeur permet seulement de préciser son type. L’attribut `isKey` permet d’identifier la propriété comme une clef.
Par la suite, elle pourra être utilisée par des mécaniques de fusion de données, ou d’archivage.
Le schéma est défini en `JavaScript`. Cela permet d’y ajouter des logiques de traitement comme des contraintes.

Dans notre exemple, nous allons définir notre propre type de données et ajouter à ce dernier une contrainte. Jade ne gère par défaut qu’une poignée de types : `string`, `number`, `boolean`.
Nous allons ajouter à cette liste le type enum (énumération). Ce type est constitué d’un tableau de valeurs. Une propriété de ce type prend une valeur parmi celles déclarées par le type.





