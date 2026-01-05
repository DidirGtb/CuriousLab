# CuriousLAB - Analyse du Tissu Economique de Neuilly-sur-Seine

## Objectif du Projet

Ce projet vise a fournir a la **Mairie de Neuilly-sur-Seine** un outil d'aide a la decision pour :

- **Service Relations Entreprises** : Mieux connaitre le tissu economique local, personnaliser l'approche envers les entreprises selon leur taille, secteur et anciennete
- **Service Urbanisme** : Comprendre la repartition geographique des entreprises, anticiper les besoins en infrastructures et planifier l'amenagement du territoire

## Structure du Projet

```
CuriousLAB_Equipe507_G7/
│
├── Dashboard/
│   ├── CuriousLab_vf.twbx           # Dashboard Tableau interactif
│   └── EQUIPE 507, G7 - POSTER.pdf  # Poster de presentation
│
└── DataPrep/
    ├── perparation.ipynb            # Notebook Jupyter - Pipeline ETL
    ├── data_final.xlsx              # Donnees consolidees (10 185 entreprises)
    ├── geoloc_results.csv           # Resultats de geolocalisaation
    └── data/
        ├── parquet/                 # 20 fichiers Parquet (donnees brutes)
        └── xlsx/                    # 20 fichiers Excel (donnees brutes)
```

## Sources de Donnees

| Source | Description |
|--------|-------------|
| **INSERN** | Liste des entreprises de Neuilly-sur-Seine (0-49 employes) |
| **Diffbot API** | Enrichissement : informations financieres, contacts, dirigeants, levees de fonds |
| **Nominatim (OpenStreetMap)** | Geocodage des adresses (latitude/longitude) |

## Pipeline de Traitement (ETL)

### 1. Extract - Import des donnees
- 20 fichiers Diffbot (board members, companies, emails, investments, locations...)
- Table de reference INSERN (10 255 entreprises initiales)

### 2. Transform - Nettoyage et enrichissement

| Etape | Description |
|-------|-------------|
| Deduplication | Suppression des doublons sur SIREN |
| Normalisation | Noms en majuscules, espaces -> underscores |
| Filtrage | Focus sur Neuilly-sur-Seine (92200) |
| Jointures | Enrichissement par Entity_id et Entity_name |
| Geocodage | Ajout latitude/longitude via Nominatim |

### 3. Load - Export
- Export Excel (`data_final.xlsx`)
- Visualisation Tableau (`CuriousLab_vf.twbx`)

## Donnees Finales

**10 185 entreprises** avec les attributs suivants :

| Categorie | Champs |
|-----------|--------|
| **Identification** | SIREN, Entity_name, Entity_id |
| **Description** | description, sector |
| **Temporel** | creation_date, creation_year, age, seniority |
| **Taille** | employees |
| **Localisation** | address, postal_code, city, latitude, longitude |
| **Statut** | isAcquired, isDissolved, isNonProfit, isPublic |
| **Financier** | revenue_currency, revenue_value, revenue_usd, revenue_eur, nbLocations |
| **Investissements** | Investment_round, Investment_date, Investment_amount, Investment_currency |
| **Contact** | Emails, Board_members |

## Technologies Utilisees

- **Python 3.x**
  - `pandas` - Manipulation de donnees
  - `numpy` - Operations numeriques
  - `geopy` - Geocodage (Nominatim)
  - `tqdm` - Barre de progression
- **Jupyter Notebook** - Developpement interactif
- **Tableau Desktop** - Visualisation et dashboard
- **Excel/Parquet** - Formats de donnees

## Installation et Utilisation

### Prerequis
```bash
pip install pandas numpy geopy tqdm openpyxl
```

### Execution du pipeline
1. Ouvrir `DataPrep/perparation.ipynb` dans Jupyter
2. Adapter les chemins des fichiers source si necessaire
3. Executer les cellules sequentiellement
4. Le fichier `data_final.xlsx` sera genere

### Visualisation
1. Ouvrir `Dashboard/CuriousLab_vf.twbx` avec Tableau Desktop
2. Explorer les donnees via les filtres et visualisations interactives

## Cas d'Usage pour la Mairie

### Service Relations Entreprises
- Identifier les entreprises par secteur d'activite
- Cibler les entreprises en croissance (levees de fonds recentes)
- Obtenir les contacts directs (emails, dirigeants)
- Segmenter par taille et anciennete

### Service Urbanisme
- Visualiser la concentration geographique des entreprises
- Identifier les zones a forte densite economique
- Planifier les infrastructures selon les secteurs presents
- Suivre l'evolution du tissu economique dans le temps

## Statistiques du Dataset

| Metrique | Valeur |
|----------|--------|
| Nombre d'entreprises | 10 185 |
| Taux de couverture Entity_id | 75% |
| Taux de geocodage | 99% |
| Nombre de colonnes | 37 |

## Auteurs

**Equipe 507 - Groupe 7**
ESILV - Ecole Superieure d'Ingenieurs Leonard de Vinci

## Licence

Projet academique - Usage interne uniquement
