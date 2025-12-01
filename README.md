# Recipe Recommendation System

This project is an intelligent recipe recommendation system. It takes a list of ingredients provided by a user and searches a large dataset of recipes to find the best matches—recipes that can be made with the ingredients provided.

The system calculates a "coverage" score for each recipe and lists any missing ingredients, allowing the user to decide what they can cook.

## How to Use

The entire logic is contained within a single Python notebook.

### 1. Requirements

First, the required Python libraries need to be installed using `pip`:

```bash
pip install pandas gensim scikit-learn spacy annoy rapidfuzz
```

Then, the English language model for `spaCy` needs to be downloaded:

```bash
python -m spacy download en_core_web_sm
```

### 2. Dataset

This script requires a recipe dataset in CSV format. I used "RecipieNLG" dataset, accesible [here](https://recipenlg.cs.put.poznan.pl/dataset)

```python
DATA_PATH = "recipenlg_sample.csv"
```

### 3. Running the Script

This project is designed to be run in Google Colab. To execute the system, open the provided notebook (.ipynb file) and run all cells in order

The script will automatically:
1.  Load and process the recipe dataset.
2.  Train a `Doc2Vec` model to understand the semantic relationships between recipes.
3.  Build an `Annoy` index for fast recipe retrieval.
4.  Use a predefined list of `user_ingredients` to find and display the top 3 matching recipes.

You can customize the ingredients to search for by editing the `user_ingredients` list within the script.

## Key Features & NLP Components 

This project implements several classic and modern Natural Language Processing components to achieve its results.

### 1. Regex Templates

*   **Implementation:** A regular expression (`ING_REGEX`) is used in the `parse_ingredient_line` function.
*   **Purpose:** To parse messy, human-written ingredient strings (e.g., `"1 1/2 cups of flour"`) and extract structured information, specifically the name of the ingredient (`"flour"`). This is a first step in cleaning the data.

### 2. Tokenization & Lexicons

*   **Implementation:** The `tokenize_ingredient_phrase` function uses a custom list of `STOPWORDS` (a lexicon).
*   **Purpose:** To break down ingredient names into individual words (tokens) and remove common, non-descriptive words (like "fresh", "and", "cup"). This helps the model focus on the most important parts of the ingredient.

### 3. Document Embeddings

*   **Implementation:** The project trains a `gensim.models.doc2vec.Doc2Vec` model.
*   **Purpose:** This is an advanced feature extraction technique. The model learns to represent each recipe as a numerical vector (an embedding). Recipes with similar ingredients and culinary styles will have similar vectors. This allows the system to find conceptually similar recipes quickly, rather than just matching keywords.

### 4. Lemmatization & Fuzzy Matching

*   **Implementation:** The `normalize_and_lemmatize_ingredient` function uses the `spaCy` library to reduce words to their base form (e.g., "eggs" to "egg"). The `rapidfuzz` library is then used in the main query logic.
*   **Purpose:** Lemmatization ensures that different forms of the same word are treated as a match. Fuzzy matching (`fuzz.token_set_ratio`) provides a "smart" comparison that correctly handles word order and partial matches, which is essential for dealing with the variability of recipe text.
