# NYC Yellow Taxi 2026 : Spark et Power BI

Projet du **Sujet 3 : Power BI et Spark (import de données Spark dans Power BI et visualisation)**.

Les 22,8 millions de courses de taxis jaunes de New York (janvier à juin 2026) sont traitées avec **Apache Spark** en trois couches (Raw, Silver, Gold). Le data mart Gold (schéma en étoile, Parquet) est ensuite **importé manuellement dans Power BI Desktop**, où nous avons construit le modèle, 18 mesures DAX et un tableau de bord de 4 pages.

## Contenu du dépôt

| Dossier / fichier | Contenu |
|---|---|
| `notebooks/01_exploration_nyc_taxi.ipynb` | Téléchargement des données TLC (couche Raw) et audit de qualité |
| `notebooks/02_etl_et_benchmarks.ipynb` | Nettoyage et enrichissement (couche Silver), benchmarks cache et partitions |
| `notebooks/03_datamart_gold.ipynb` | Schéma en étoile (couche Gold) exporté en Parquet |
| `powerbi/NYC_Taxi_2026.pbip` | Projet Power BI : modèle, mesures DAX, 4 pages de tableau de bord |
| `rapport.pdf` | Rapport final du projet |
| `presentation.pptx` | Présentation de soutenance (24 diapositives, notes d'orateur incluses) |
| `spark_data/` (local, non versionné, 1,4 Go) | Couches Raw, Silver et Gold produites par les notebooks |

## Chiffres clés

| Indicateur | Valeur |
|---|---|
| Lignes brutes | 22 836 530 |
| Courses valides (Silver / Gold) | 21 719 822 (95,11 %) |
| Chiffre d'affaires | 657,6 M$ |
| Panier moyen | 30,28 $ |
| Part des paiements par carte | 66,03 % |

## Exécution

### 1. Spark (Windows)

Prérequis : Python 3.12+, Java 17 ou 21, et `winutils.exe` dans `C:\hadoop\bin`.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Exécuter ensuite les notebooks dans l'ordre :
- `01` télécharge les 6 fichiers dans `C:\spark_data\raw` ;
- `02` écrit la couche Silver dans `C:\spark_data\silver` ;
- `03` écrit la couche Gold dans `C:\spark_data\gold`.

### 2. Power BI

1. Ouvrir `powerbi/NYC_Taxi_2026.pbip` avec Power BI Desktop.
2. Si la couche Gold n'est pas dans `C:\spark_data\gold\`, modifier le paramètre `GoldPath` (Transform data → Manage Parameters).
3. Cliquer sur **Refresh**.

## Source des données

NYC Taxi & Limousine Commission (TLC) : https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
