# Le jeu de données
Ce tutoriel a pour fin une mise en pratique sommaire de JADE.
# JSON
Le format JSON est de fait un format simple. Dédié à l’échange d’information, il se base sur un couple, commun et éprouvé en informatique, la clef valeur.

Cette simplicité accompagnée de l’adoption massive de JavaScript l’a popularisé. Mais elle a bien entendu un prix, le format JSON est fade.
 
Une initiative JSON Schema a émergé ambitionnant a minima de lister les ingrédients a priori mis dans un document. Mais aujourd’hui, d’autres perspectives sont permises.
# JSON AS DOMAIN
Le projet JADE (JSON AS DOMAIN) a pour ambition d’assaisonner le format JSON. La fin est de dépasser le cadre simple d’une schématisation des données, déjà répondu par JSON Schema.

Le projet JADE prétend offrir la possibilité de définir un langage. Les documents JSON seront des pages de livres écrites dans ce langage.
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
Le magasin de données dit Store est un tableau en mémoire chargeant à la fois les schémas de données et les données les respectant.

    var store = new hyperstore.Store();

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

Il est ainsi possible d’associer à une entité des comportements et tout spécialement des contraintes. Par ce biais, il est alors possible de dépasser le cadre d’un vocabulaire pour atteindre celui d’une grammaire.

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
Cela est suffisant pour l’exemple. Par la suite, ce schéma évoluera pour adresser un scope plus large de situations.

Au niveau de la définition des propriétés, une nouvelle syntaxe est présentée : `{ type: "string", isKey: true }`. Cette syntaxe permet de détailler les caractéristiques de la propriété. La syntaxe clef valeur permet seulement de préciser son type. L’attribut `isKey` permet d’identifier la propriété comme une clef.
Par la suite, elle pourra être utilisée par des mécaniques de fusion de données, ou d’archivage.
Le schéma est défini en `JavaScript`. Cela permet d’y ajouter des logiques de traitement comme des contraintes.

Dans notre exemple, nous allons définir notre propre type de données et ajouter à ce dernier une contrainte. Jade ne gère par défaut qu’une poignée de types : `string`, `number`, `boolean`.
Nous allons ajouter à cette liste le type enum (énumération). Ce type est constitué d’un tableau de valeurs. Une propriété de ce type prend une valeur parmi celles déclarées par le type.

    exports.schema = {
        id: "MyDataSchema",
        types: {
            enum: {
                values: [],
                constraints: {
                    "invalid": {
                        message: "Invalid value.",
                        check: function (val) {
                            return this.values.indexOf(val) !== -1;
                        }
                    }
                }
            },
        },

Une contrainte a été définie. Cette contrainte s’assure que la valeur qui sera associée à la propriété pour une instance de l’entité est égale à l’une déclarée pour le type.

Pour qualifier une propriété avec ce nouveau type, il suffit d’utiliser la déclaration de type étendue (`{type : "enum" , values…}`). Nous allons utiliser le type `enum` pour cadrer les types attendues pour les propriétés de notre set de données structurées. Dès lors nous changeons la déclaration de l’entité Property.

    Property: {
            properties : {
                name : { type: "string", isKey: true },
                type : { type: "enum", values: ["string", "boolean", "array", "number", 
                       "object", "value", "whitespace", "null"], defaultValue: "string" },
            }
        },

Le plus compliqué semble être la gymnastique à réaliser entre les termes qui sont ceux de notre formalisme et ceux qui proviennent de JADE.

Le fait de permettre pour la clef `type` une saisie étendue d’informations, il est possible dès lors d’y ajouter ses propres attributs tels que *values* qui liste les valeurs attendues associées à un type enum.
L’attribut *defaultValue* propose quant à lui de spécifier une valeur par défaut lors de l’instanciation d’un type.
Dans notre cas, par défaut une propriété se verra associée le type `string`.
Une fois, le schéma défini, il est temps de se lancer dans une mise en œuvre de celui-ci.
##Définition d’un document
Pour se faire, nous créons un document JSON. Nous allons pour l’exemple définir une seule donnée : *Item*.

    {
        "name": "Todo",
        "Data": {
            "id": "TodoDataId",
            "Entities": [
                {
                    "name": "Item",
                    "Properties": [
                        { "name": "id", "type": "string" },
                        { "name": "title", "type": "string" },
                        { "name": "completed", "type": "boolean"}
                    ]
                }
            ]
        }
    }

Nous avons repris les termes définis dans le schéma : *Data*, *Entities*, *Properties*…

Une fois le document produit, nous allons pouvoir le consommer à travers Jade et tirer parti des mécaniques de validation, de sessions…

Ce document peut ne pas être saisi manuellement, nous allons voir ci-après une saisie programmatique de ce dernier.
###Initialisation de JADE
Nous allons instancier JADE et charger le schéma de notre exemple.

    var hyperstore = require('hyperstore');
    var store = new hyperstore.Store();
    var jsdataSchema = require('./schemas/data.jade.js').schema;
    var schema = store.loadSchema(jsdataSchema);

Ci-dessous, les lignes nécessaires pour charger le document JSON présenté au paragraphe précédent.

     var domain = store.createDomain("MyDomain", schema);
     var data = require('./data/data.json');
     var elements = domain.loadFromJson(data);

Maintenant, les lignes menant au même résultat mais programmatiquement.

    var domain = store.createDomain("MyDomain", schema);
    var application = domain.create("Application");
    application.name = "Todo";
    application.Data = domain.create("Data");
    application.Data.id = "TodoDataId";

    var item = domain.create("Entity");
    item.name = "Item";
    var id = domain.create("Property");
    id.name = "id";
    id.type = "string";

    var title = domain.create("Property");
    title.name = "title";
    title.type = "string";
    
    var completed = domain.create("Property");
    completed.name = "completed";
    completed.type = "boolean";

    item.Properties.add(id);
    item.Properties.add(title);
    item.Properties.add(completed);

    application.Data.Entities.add(item);

Si nous saisissons *xxx*  comme type pour une des propriétés, la contrainte que nous avons définie ne sera pas validée et un message d’erreur sera listé.
Maintenant que nous disposons d’un schéma de données, que nous savons comment produire des domaines de données le respectant, nous allons présenter une nouvelle fonctionnalité de JADE : l’**extension de domaine**
##L’extension de domaine
JADE permet d’étendre un domaine. Cette extension a plusieurs visages : *extension d’un schéma*, *définition d’un cadre de travail*.
###Extension d’un schéma
Vous pouvez souhaiter enrichir un schéma de domaine déjà défini. Cette extension permet d’ajouter de nouvelles entités, de nouvelles associations, mais également de modifier ce qui a déjà été défini (ajout de nouvelles contraintes, ajout d’une propriété…).

Dans le cas de notre exemple, nous allons définir une extension de schéma qui va nous permettre de qualifier les données. Nous pourrons ainsi produire des jeux de données *pertinents*. Nous ne nous attendons pas à retrouver les mêmes chaines de caractères pour une propriété *prénom* de type `string` et une propriété *adresse* de type `string`.

Notre nouveau schéma va étendre le premier via l’utilisation du mot clef `extends`.
Ensuite nous allons ajouter une référence à l’entité *Property* qui pointera vers une entité *Qualifier*.
Cette entité *Qualifier* permettra de qualifier la propriété.

    var chance = require('chance').Chance();

    exports.schema = {
        id : "MyChanceDataSchema",
        extends: "MyDataSchema",
        Entity: {
            properties: {
                repeat: { type: "number", defaultValue : 1 },
            }
        },
        Property: {
            constraints: {
                "only one qualifier can be defined" : {
                    message: "only one qualifier can be defined",
                    check : function () {
                        return true;
                    }
                }
            },
            references : {
                stringQualifier : {
                    end : "StringQualifier",
                    kind : "1=>1"
                },
                boolQualifier : {
                    end : "BoolQualifier",
                    kind : "1=>1"
                },
                wordQualifier : {
                    end : "WordQualifier",
                    kind : "1=>1"
                },
                nameQualifier : {
                    end : "NameQualifier",
                    kind : "1=>1"
                },

Nous avons défini plusieurs *Qualifier*. Nous allons nous baser sur la librairie `chance.js` pour générer des valeurs pertinentes à partir de ce qui sera saisi au sein des *Qualifier*. Ci-dessous, trois *Qualifier*s que nous utiliserons dans le cas de notre exemple.

    BoolQualifier : {
        extends: "Qualifier",
        properties: {
            likelihood: { type: "number" },
            __qualify: function () {
                return chance.bool({ likelihood: this.likelihood });
            }
        },
    },
    StringQualifier : {
        extends: "Qualifier",
        properties: {
            length: { type: "number" },
            pool: { type: "string" },
            __qualify: function () {
                return chance.string({ length: this.length, pool: this.pool });
            } 
        },
    },    
    WordQualifier : {
        extends: "Qualifier",
        properties: {
            syllables: { type: "number" },
            length: { type: "number" },
            __qualify: function () {
                return chance.word({ length: this.length, syllables: this.syllables });
            }
        },
    },

Comme vous le notez, ces extraits de code présentent une nouvelle fonctionnalité, la possibilité de produire une propriété dite calculée (la propriété *_qualify*).
Cette propriété est dite calculée puisqu’elle est liée à l’exécution d’une fonction. Dans l’exemple, elle fait appel à la librairie *chance.js* pour générer la valeur attendue.

La finalité de l’exemple est de produire des jeux de données à partir de domaine qui respecteront notre premier schéma. Nous ne savons pas quel *Qualifier* sera finalement utilisé par une propriété.
Nous allons donc utiliser une propriété calculée (`qualifier`) sur l’entité *Property* afin d’accéder par une mécanique commune quel que soit le *Qualifier* réellement choisi.
En sus, nous allons ajouter une contrainte vérifiant que le domaine n’indique pas deux *Qualifier*s pour une même *Property*.

    Property: {
        constraints: {
            "only one qualifier can be defined" : {
                message: "only one qualifier can be defined",
                check : function (self, ctx) {
                    var result = 0 + (null != self.stringQualifier) 
                + (null != self.boolQualifier) 
                + (null != self.wordQualifier) 
                + (null != self.nameQualifier) 
                + (null != self.enumQualifier);
                    return result < 2;
                }
            }
        },
        properties: {
            qualifier: function () {
                return this.stringQualifier ? this.stringQualifier : 
                    this.boolQualifier ? this.boolQualifier : 
                    this.wordQualifier ? this.wordQualifier : 
                    this.nameQualifier ? this.nameQualifier : 
                    this.enumQualifier ? this.enumQualifier : null;
            }
        },

Nous allons charger ce schéma et qualifier le domaine de données défini précédemment.

Pour qualifier notre domaine, nous allons utiliser une autre fonctionnalité de JADE. Cette fonctionnalité nommée *Scope* permet de définir un cadre de travail pour un domaine donné. Les modifications réalisées dans un cadre de travail n’impactent pas automatiquement le domaine lié, cela permet de pouvoir évaluer des modifications avant leur application. A la fin des traitements, lors du déchargement du *scope*, il est possible de demander d’appliquer sur le domaine toutes les modifications qui ont eu lieu dans ce *scope*. Cette mécanique repose sur le fait que JADE implémente le pattern *CQRS* (Command Query Responsibility Segregation). Il y a une séparation claire entre la lecture d’une information et sa mise à jour.

Il est dès lors possible de s’abonner à des évènements précis observés par JADE (Création, Modification d’une donnée…).

Un cadre de travail permet de charger des données temporairement. Dans le cadre de notre exemple, nous allons qualifier les données de notre domaine.
Pour se faire, nous allons utiliser un document JSON dédié.

###Utilisation d’un cadre de travail
Nous allons produire un nouveau JSON, nous n’allons pas redéfinir notre entité *Item*, nous allons reposer sur la mécanique de fusion intégrée à JADE. Celle-ci se base sur les clefs indiquées via l’attribut *isKey* au sein du schéma d’un domaine.

Ainsi, le document ci-dessous permet de qualifier chacune des propriétés sans pour autant avoir besoin de re-préciser leur type ou toute autre information.

    {
        "name": "Todo",
        "Data": {
            "id": "TodoDataId",
            "Entities": [ {
                    "name": "Item",
                    "repeat": 2,
                    "Properties": [
                        { "name": "id", "stringQualifier": { } },
                        { "name": "title", "wordQualifier": { "syllables": 2 } },
                        { "name": "status", "boolQualifier": { } }
                    ]
                }
            ]
        }
    }

Nous allons charger ce document à travers un cadre de travail dédié (scope).

    var scope = new Hyperstore.DomainScope(domain, "ChanceScope");
    var jsonChanceData = require('./data/data.chance.json');
    scope.loadFromJson(jsonChanceData);
    // […]
    scope.unload();

Ce document désormais chargé, les propriétés de mon domaine (*id*, *title*, *status*) sont désormais qualifiées dans le scope.
La méthode `unload` permet de décharger un scope, pour appliquer les modifications qui ont eu lieu dans ce dernier, il suffit de passer le paramètre `true`.
##Générer un jeu de données
Disposant désormais de données qualifiées, nous pouvons générer un jeu *pertinent* de données.
Pour se faire, nous allons parcourir notre domaine, et faire appel pour chaque propriété à son *Qualifier*.

    var entities = {};
    scope.root.Data.Entities.forEach(function (x) {
  
        var entityName_s = x.name + 's';
        entities[entityName_s] = [];   
    
        for (var i = 0; i < x.repeat; i++) {
            var json = {};
        
            x.Properties.forEach(function (y) {
            
                var qualifier = y.qualifier;
                if (!qualifier)
                    return;
            
                json[y.name] = qualifier.qualify;
            });
        
            entities[entityName_s].push(json);
        }
    });

Le résultat de l'exécution est le suivant

    {
        "Items": [
            {
                "id": "qWzLZH123",
                "title": "avonu",
                "completed": true
            },
            {
                "id": "aRlniva155",
                "title": "hupin",
                "completed": false
            }
        ]
    }

Nous retrouvons bien des instances d'*Item*s avec pour chaque propriété une valeur *qualifiée*.

Vous retrouverez le code du tutoriel à cette adresse:
https://github.com/Hyperstore/Jade/tree/master/poc/lejeudedonnees