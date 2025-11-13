# Aujourd'hui

- [x] 🔺 Finir l'implémentation EQ2030 ✅ 2025-02-19
	- [x] Finir la MR de clean du code mort dans le back pour EQ2030 ✅ 2025-02-18
- [x] Relire la MR de Léo ✅ 2025-02-18
- [ ] Régler le problème de synchronisation en Drupal et Angular ^f4bd06
- [x] Créer un compte Trusty ✅ 2025-02-18

## Prise de notes (Bug de synchronisation base de données Drupal)

Le message d'erreur que je vois lors de la synchronisation 
> Agencies update with Drupal failed com.fasterxml.jackson.core.JsonParseException: Unexpected character ('<' (code 60)): expected a valid value (JSON String, Number, Array, Object or token 'null', 'true' or 'false') at \[Source: REDACTED (`StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` disabled); line: 1, column: 1 ]

En ajoutant le fichier suivant de le mock Drupal, je n'ai pas d'erreur en local lors de la synchronisation :

```json
{

  "1161751": {

    "id": "1161751",

    "uuid": "a3144757-8ef8-4c28-a6c1-e61bb38c6a6c",

    "changed": 1739456850,

    "title": "BGE Sud Ouest",

    "alias_url": "/organisme/bge-sud-ouest/toulouse-3",

    "field_secteur_activite": [

      "Energy and Greentech",

      "Industry 4.0 : Robotics and IOT",

      "Biotech, Medtech and e-health",

      "Digital: AI and quantum computer",

      "Agritech and Foodtech",

      "Autre"

    ],

    "field_f_organisme_adresse": {

      "langcode": null,

      "country_code": "FR",

      "administrative_area": null,

      "locality": "Toulouse",

      "dependent_locality": null,

      "postal_code": "31100",

      "sorting_code": "",

      "address_line1": "2 place du capitole",

      "address_line2": "",

      "organization": "",

      "given_name": null,

      "additional_name": null,

      "family_name": null

    },

    "field_telephone": "05 61 61 45 00",

    "field_email": "bge31@creer.fr",

    "field_site_web": {

      "uri": "https://www.creer.fr/",

      "title": "",

      "options": []

    },

    "field_services_d_accueil_et_d_ac": [

      {

        "id": "4036",

        "name": "Accueil et information",

        "id_service_organisme": "1",

        "moments": [

          {

            "id": "1255",

            "name": "J'envisage d'entreprendre"

          },

          {

            "id": "1256",

            "name": "Je prépare ma création"

          },

          {

            "id": "1257",

            "name": "Je prépare ma reprise"

          },

          {

            "id": "561",

            "name": "Je transmets"

          }

        ]

      },

      {

        "id": "5557",

        "name": "Accompagnement",

        "id_service_organisme": "2",

        "moments": [

          {

            "id": "1256",

            "name": "Je prépare ma création"

          },

          {

            "id": "1257",

            "name": "Je prépare ma reprise"

          },

          {

            "id": "1259",

            "name": "Je gère"

          },

          {

            "id": "560",

            "name": "Je développe"

          },

          {

            "id": "561",

            "name": "Je transmets"

          }

        ]

      },

      {

        "id": "4034",

        "name": "Réseaux de créateurs/repreneurs/micro-entrepreneurs",

        "id_service_organisme": "4",

        "moments": []

      }

    ],

    "field_fo_activite": [

      {

        "id": "3550",

        "name": "Artisanale"

      },

      {

        "id": "3552",

        "name": "Libérale"

      },

      {

        "id": "3549",

        "name": "Agricole"

      },

      {

        "id": "3551",

        "name": "Agent Commercial"

      },

      {

        "id": "3554",

        "name": "Commerciale"

      },

      {

        "id": "3553",

        "name": "Industrielle"

      },

      {

        "id": "3555",

        "name": "Artisanale et commerciale"

      },

      {

        "id": "3556",

        "name": "Artiste auteur"

      },

      {

        "id": "3557",

        "name": "Je ne sais pas"

      }

    ],

    "field_dept_intervention": [

      {

        "id": "3733",

        "name": "Gard",

        "number": "30"

      },

      {

        "id": "3681",

        "name": "Gers",

        "number": "32"

      },

      {

        "id": "3734",

        "name": "Gironde",

        "number": "33"

      },

      {

        "id": "3685",

        "name": "Haute-Garonne",

        "number": "31"

      }

    ],

    "field_organisme_rattachement": [

      {

        "id": "22760",

        "name": "Accélérateurs Création Individuelle",

        "description": null,

        "field_capcrea": false,

        "field_image": null,

        "field_specialiste_deeptech": false,

        "field_deeptech": false,

        "field_quartier_eq2030": true,

        "field_secteur_activite": [

          "Energy and Greentech",

          "Industry 4.0 : Robotics and IOT",

          "Biotech, Medtech and e-health",

          "Digital: AI and quantum computer",

          "Agritech and Foodtech"

        ],

        "field_nb_emplois_prevus": [],

        "field_associe": [

          "Peu importe"

        ],

        "field_type_financement": []

      },

      {

        "id": "22759",

        "name": "Accompagnements renforcés",

        "description": null,

        "field_capcrea": false,

        "field_image": null,

        "field_specialiste_deeptech": false,

        "field_deeptech": false,

        "field_quartier_eq2030": true,

        "field_secteur_activite": [

          "Energy and Greentech",

          "Industry 4.0 : Robotics and IOT",

          "Biotech, Medtech and e-health",

          "Digital: AI and quantum computer",

          "Agritech and Foodtech"

        ],

        "field_nb_emplois_prevus": [],

        "field_associe": [

          "Peu importe"

        ],

        "field_type_financement": []

      },

      {

        "id": "4018",

        "name": "BGE",

        "description": "<p>BGE accompagne les entrepreneurs à toutes les étapes de la création/reprise d'entreprise, depuis l'émergence de l'idée jusqu'à l'appui au développement des jeunes entreprises, et ce quelle que soit la situation personnelle des porteurs de projet (demandeur d'emploi, allocataire du RSA, salarié, …) et la nature de leur projet.</p>\r\n\r\n<p paraeid=\"{74aa9ebf-b0a0-44d3-8090-0999353021f3}{26}\" paraid=\"637218168\">Premier réseau indépendant d’aide à la création d’entreprises en France, créé il y a 40 ans, BGE compte aujourd’hui plus de 550 structures d’accueil déployées sur l’ensemble du territoire, qu'animent 1 300 professionnels de la création d'entreprise.&nbsp;</p>\r\n\r\n<p paraeid=\"{74aa9ebf-b0a0-44d3-8090-0999353021f3}{38}\" paraid=\"1031970349\">Chaque année, BGE accompagne la création de 18 000 entreprises en France, depuis l’émergence de l’idée jusqu’au développement de l’entreprise à 3 ans.&nbsp;&nbsp;</p>\r\n\r\n<p paraeid=\"{74aa9ebf-b0a0-44d3-8090-0999353021f3}{46}\" paraid=\"1760941973\">Conseils, accompagnement longue durée, test au sein d’une couveuse, hébergement dans un incubateur, catalogue de formation… les outils du réseau BGE sont variés.&nbsp;</p>\r\n",

        "field_capcrea": true,

        "field_image": null,

        "field_specialiste_deeptech": false,

        "field_deeptech": false,

        "field_quartier_eq2030": false,

        "field_secteur_activite": [

          "Energy and Greentech",

          "Industry 4.0 : Robotics and IOT",

          "Biotech, Medtech and e-health",

          "Digital: AI and quantum computer",

          "Agritech and Foodtech"

        ],

        "field_nb_emplois_prevus": [],

        "field_associe": [],

        "field_type_financement": []

      }

    ],

    "field_observation_1": null,

    "field_logo": {

      "id": "47545",

      "url": "/sites/default/files/migrated_files/image/59/0/64590.bmp",

      "filename": "Logo BGE creer.bmp",

      "filemime": "image/x-ms-bmp",

      "filesize": 43510,

      "alt": "BGE Sud Ouest",

      "height": null,

      "width": null

    },

    "field_gender": null,

    "field_qpv": false,

    "field_bool_handicap": false,

    "field_age_rank": null,

    "field_geofield": {

      "lat": 43.603909230343,

      "lng": 1.444151952813

    },

    "field_reseau": "Accélérateurs Création Individuelle",

    "field_cartographie": [

      {

        "id_sous_moment_de_vie": "1",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009",

          "2001",

          "2002",

          "2003",

          "2004",

          "2005",

          "2006",

          "2007",

          "3001",

          "3002",

          "3003",

          "3004"

        ]

      },

      {

        "id_sous_moment_de_vie": "2",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009",

          "2001",

          "2002",

          "2003",

          "2004",

          "2005",

          "2006",

          "2007",

          "3001",

          "3002",

          "3003",

          "3004"

        ]

      },

      {

        "id_sous_moment_de_vie": "4",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1008",

          "1009",

          "2001",

          "2002",

          "2003",

          "2004",

          "2005",

          "2006",

          "2007",

          "3001",

          "3002",

          "3003",

          "3004"

        ]

      },

      {

        "id_sous_moment_de_vie": "3",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009",

          "2001",

          "2002",

          "2003",

          "2004",

          "2005",

          "2006",

          "2007",

          "3001",

          "3002",

          "3003",

          "3004"

        ]

      },

      {

        "id_sous_moment_de_vie": "5",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009",

          "1011",

          "2001",

          "2002",

          "2003",

          "2004",

          "2005",

          "2006",

          "2007",

          "3001",

          "3002",

          "3003",

          "3004",

          "3005"

        ]

      },

      {

        "id_sous_moment_de_vie": "6",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009",

          "1011",

          "2001",

          "2002",

          "2003",

          "2004",

          "2005",

          "2006",

          "2007",

          "3001",

          "3002",

          "3003",

          "3004",

          "3005"

        ]

      },

      {

        "id_sous_moment_de_vie": "7",

        "id_theme": []

      }

    ],

    "field_organisme_accompagnement": [

      {

        "id": "20841",

        "name": "Accompagnement au développement de l'entreprise",

        "id_service_organisme": "6",

        "moments": [

          {

            "id": "560",

            "name": "Je développe"

          }

        ]

      },

      {

        "id": "4040",

        "name": "Conseils en reprise/transmission",

        "id_service_organisme": "11",

        "moments": [

          {

            "id": "1257",

            "name": "Je prépare ma reprise"

          },

          {

            "id": "561",

            "name": "Je transmets"

          }

        ]

      },

      {

        "id": "4039",

        "name": "Conseils et accompagnement au montage de projet",

        "id_service_organisme": "7",

        "moments": [

          {

            "id": "1256",

            "name": "Je prépare ma création"

          }

        ]

      },

      {

        "id": "4038",

        "name": "Suivi de la jeune entreprise",

        "id_service_organisme": "9",

        "moments": [

          {

            "id": "1259",

            "name": "Je gère"

          }

        ]

      }

    ],

    "field_calendar_agenda": null,

    "field_categorie_d_organisme": "inventaire",

    "field_url_formulaire": ""

  },

  "1227179": {

    "id": "1227179",

    "uuid": "ea8ff58b-d10c-42a1-9551-588252d17857",

    "changed": 1739456732,

    "title": "Organisme de test de remontée EQ 2030",

    "alias_url": "/organisme/organisme-test-remontee-eq-2030/toulouse",

    "field_secteur_activite": [],

    "field_f_organisme_adresse": {

      "langcode": null,

      "country_code": "FR",

      "administrative_area": null,

      "locality": "Toulouse",

      "dependent_locality": null,

      "postal_code": "31100",

      "sorting_code": "",

      "address_line1": "3 Chemin du Pigeonnier de la Cépière",

      "address_line2": "",

      "organization": "",

      "given_name": null,

      "additional_name": null,

      "family_name": null

    },

    "field_telephone": "05 61 61 45 20",

    "field_email": "test_de_remontee@yopmail.com",

    "field_site_web": {

      "uri": "https://www.creer.fr/",

      "title": "",

      "options": []

    },

    "field_services_d_accueil_et_d_ac": [

      {

        "id": "4036",

        "name": "Accueil et information",

        "id_service_organisme": "1",

        "moments": [

          {

            "id": "1255",

            "name": "J'envisage d'entreprendre"

          },

          {

            "id": "1256",

            "name": "Je prépare ma création"

          },

          {

            "id": "1257",

            "name": "Je prépare ma reprise"

          },

          {

            "id": "561",

            "name": "Je transmets"

          }

        ]

      },

      {

        "id": "5557",

        "name": "Accompagnement",

        "id_service_organisme": "2",

        "moments": [

          {

            "id": "1256",

            "name": "Je prépare ma création"

          },

          {

            "id": "1257",

            "name": "Je prépare ma reprise"

          },

          {

            "id": "1259",

            "name": "Je gère"

          },

          {

            "id": "560",

            "name": "Je développe"

          },

          {

            "id": "561",

            "name": "Je transmets"

          }

        ]

      },

      {

        "id": "4035",

        "name": "Centre de formalités des entreprises (CFE)",

        "id_service_organisme": "3",

        "moments": [

          {

            "id": "1258",

            "name": "Je me lance"

          },

          {

            "id": "1259",

            "name": "Je gère"

          },

          {

            "id": "560",

            "name": "Je développe"

          },

          {

            "id": "561",

            "name": "Je transmets"

          }

        ]

      },

      {

        "id": "4034",

        "name": "Réseaux de créateurs/repreneurs/micro-entrepreneurs",

        "id_service_organisme": "4",

        "moments": []

      }

    ],

    "field_fo_activite": [

      {

        "id": "3550",

        "name": "Artisanale"

      },

      {

        "id": "3552",

        "name": "Libérale"

      },

      {

        "id": "3549",

        "name": "Agricole"

      },

      {

        "id": "3551",

        "name": "Agent Commercial"

      },

      {

        "id": "3554",

        "name": "Commerciale"

      },

      {

        "id": "3553",

        "name": "Industrielle"

      },

      {

        "id": "3555",

        "name": "Artisanale et commerciale"

      },

      {

        "id": "3556",

        "name": "Artiste auteur"

      },

      {

        "id": "3557",

        "name": "Je ne sais pas"

      }

    ],

    "field_dept_intervention": [

      {

        "id": "3715",

        "name": "Ariège",

        "number": "09"

      },

      {

        "id": "3726",

        "name": "Corrèze",

        "number": "19"

      },

      {

        "id": "3698",

        "name": "Dordogne",

        "number": "24"

      },

      {

        "id": "3733",

        "name": "Gard",

        "number": "30"

      },

      {

        "id": "3681",

        "name": "Gers",

        "number": "32"

      },

      {

        "id": "3734",

        "name": "Gironde",

        "number": "33"

      },

      {

        "id": "3685",

        "name": "Haute-Garonne",

        "number": "31"

      },

      {

        "id": "3711",

        "name": "Hautes-Pyrénées",

        "number": "65"

      },

      {

        "id": "3735",

        "name": "Hérault",

        "number": "34"

      },

      {

        "id": "3707",

        "name": "Lot",

        "number": "46"

      },

      {

        "id": "3693",

        "name": "Lot-et-Garonne",

        "number": "47"

      },

      {

        "id": "3753",

        "name": "Tarn",

        "number": "81"

      },

      {

        "id": "3704",

        "name": "Tarn-et-Garonne",

        "number": "82"

      }

    ],

    "field_organisme_rattachement": [

      {

        "id": "22760",

        "name": "Accélérateurs Création Individuelle",

        "description": null,

        "field_capcrea": false,

        "field_image": null,

        "field_specialiste_deeptech": false,

        "field_deeptech": false,

        "field_quartier_eq2030": true,

        "field_secteur_activite": [

          "Energy and Greentech",

          "Industry 4.0 : Robotics and IOT",

          "Biotech, Medtech and e-health",

          "Digital: AI and quantum computer",

          "Agritech and Foodtech"

        ],

        "field_nb_emplois_prevus": [],

        "field_associe": [

          "Peu importe"

        ],

        "field_type_financement": []

      }

    ],

    "field_observation_1": null,

    "field_logo": null,

    "field_gender": null,

    "field_qpv": false,

    "field_bool_handicap": false,

    "field_age_rank": null,

    "field_geofield": {

      "lat": 43.5854958,

      "lng": 1.4003247

    },

    "field_reseau": "Accélérateurs Création Individuelle",

    "field_cartographie": [

      {

        "id_sous_moment_de_vie": "1",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009"

        ]

      },

      {

        "id_sous_moment_de_vie": "2",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009"

        ]

      },

      {

        "id_sous_moment_de_vie": "4",

        "id_theme": []

      },

      {

        "id_sous_moment_de_vie": "3",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009"

        ]

      },

      {

        "id_sous_moment_de_vie": "5",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009"

        ]

      },

      {

        "id_sous_moment_de_vie": "6",

        "id_theme": [

          "1001",

          "1002",

          "1003",

          "1004",

          "1005",

          "1006",

          "1007",

          "1008",

          "1009"

        ]

      },

      {

        "id_sous_moment_de_vie": "7",

        "id_theme": []

      }

    ],

    "field_organisme_accompagnement": [

      {

        "id": "4042",

        "name": "Accompagnement associé à un financement",

        "id_service_organisme": "5",

        "moments": [

          {

            "id": "1256",

            "name": "Je prépare ma création"

          },

          {

            "id": "1257",

            "name": "Je prépare ma reprise"

          },

          {

            "id": "1259",

            "name": "Je gère"

          },

          {

            "id": "560",

            "name": "Je développe"

          }

        ]

      },

      {

        "id": "20841",

        "name": "Accompagnement au développement de l'entreprise",

        "id_service_organisme": "6",

        "moments": [

          {

            "id": "560",

            "name": "Je développe"

          }

        ]

      },

      {

        "id": "4040",

        "name": "Conseils en reprise/transmission",

        "id_service_organisme": "11",

        "moments": [

          {

            "id": "1257",

            "name": "Je prépare ma reprise"

          },

          {

            "id": "561",

            "name": "Je transmets"

          }

        ]

      },

      {

        "id": "4039",

        "name": "Conseils et accompagnement au montage de projet",

        "id_service_organisme": "7",

        "moments": [

          {

            "id": "1256",

            "name": "Je prépare ma création"

          }

        ]

      },

      {

        "id": "4037",

        "name": "Parrainage-Mentorat",

        "id_service_organisme": "8",

        "moments": [

          {

            "id": "1259",

            "name": "Je gère"

          },

          {

            "id": "560",

            "name": "Je développe"

          }

        ]

      },

      {

        "id": "4038",

        "name": "Suivi de la jeune entreprise",

        "id_service_organisme": "9",

        "moments": [

          {

            "id": "1259",

            "name": "Je gère"

          }

        ]

      },

      {

        "id": "4041",

        "name": "Test de l'activité",

        "id_service_organisme": "10",

        "moments": [

          {

            "id": "1256",

            "name": "Je prépare ma création"

          }

        ]

      }

    ],

    "field_calendar_agenda": null,

    "field_categorie_d_organisme": "inventaire",

    "field_url_formulaire": "https://www.creer.fr/nous-rencontrer/"

  }

}
```

- Ajout de le logs pour vérifier que la réponse de Drupal en recette n'est pas une page HTLM d'erreur ce qui provoquerait le problème de parsing !
- 💡 **Le problème est peut-être infra, notre API n'est pas autorisé à communiquer avec l'API Drupal ?**

---
## Toutes les tâches en cours
```tasks
not done
group by function task.file.filename
```



