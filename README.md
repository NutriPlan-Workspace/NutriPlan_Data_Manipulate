# Data Manipulation & Processing Pipeline

This directory contains a suite of Jupyter Notebooks designed to collect, process, enrich, and migrate food data for the NutriPlan application. The pipeline handles everything from raw data crawling to final database insertion.

## 🔄 Workflow Overview

The data travels through the following stages:
1.  **Crawling**: Fetching raw food data and images from external APIs.
2.  **Cleaning & Manipulation**: Removing duplicates, handling missing values, and normalizing formats.
3.  **Enrichment (AI)**: Using GPT-4o to categorize foods and Extracting features (TF-IDF) for recommendation systems.
4.  **Asset Management**: Uploading images to Cloudinary.
5.  **Database Ingestion**: Transforming relational CSV data into MongoDB documents.

## 📂 Notebook Descriptions

### 1. `CrawlData.ipynb`
**Purpose**: Primary data collection tool.
-   **Operations**:
    -   Fetches food IDs and detailed nutritional info from external APIs (e.g., EatThisMuch).
    -   Downloads food images locally.
    -   Saves raw data into structured CSV files (`foods.csv`, `nutritions.csv`, `ingredients.csv`, etc.).
-   **Key Libraries**: `requests`, `pandas`

### 2. `DataManipulate.ipynb`
**Purpose**: Data cleaning and intermediate processing.
-   **Operations**:
    -   Removes duplicate records and handles missing values.
    -   Standardizes specific fields (e.g., `tag_cloud`).
    -   Merges various raw CSV sources for analysis.
    -   Filters recipes vs. simple food items.

### 3. `Food_ContentBase.ipynb`
**Purpose**: Feature engineering for recommendation algorithms.
-   **Operations**:
    -   Cleans and processes text data (keywords, tags).
    -   Applies **TF-IDF** (Term Frequency-Inverse Document Frequency) to create numerical vectors from text descriptions.
    -   Prepares data for content-based filtering models.
-   **Key Libraries**: `scikit-learn` (TfidfVectorizer), `nltk`

### 4. `CallGPT_4o_categorize.ipynb`
**Purpose**: AI-powered data categorization.
-   **Operations**:
    -   Uses the GitHub AI Inference API (GPT-4o) to assign categories to food items based on their names and keywords.
    -   Maps generic AI categories to the system's predefined category hierarchy.
    -   Handles API rate limiting with token rotation.
-   **Key Libraries**: `requests` (OpenAI-compatible API calls)

### 5. `PushImage.ipynb`
**Purpose**: Image hosting & CDN management.
-   **Operations**:
    -   Reads local images downloaded by the crawler.
    -   Uploads them to **Cloudinary**.
    -   Generates a mapping CSV (`uploaded_images.csv`) linking local Food IDs to secure Cloudinary URLs.
-   **Key Libraries**: `cloudinary`

### 6. `PushintoDB.ipynb`
**Purpose**: Final ETL (Extract, Transform, Load) to MongoDB.
-   **Operations**:
    -   Reads all processed CSV files (foods, nutrients, images, categories).
    -   Transforms flat CSV rows into nested MongoDB JSON documents.
    -   Handles `ObjectId` generation and Foreign Key mapping.
    -   Inserts data into the `foods` collection in MongoDB Atlas.
-   **Key Libraries**: `pymongo`, `pandas`

## 🛠 Prerequisites

To run these notebooks, you will need:

1.  **Google Drive**: Most notebooks expect to be mounted in Google Colab with access to specific Drive paths (e.g., `/content/drive/MyDrive/CodeEngine/Dataset`).
2.  **Environment Variables / Keys**:
    -   `YOUR_GITHUB_TOKEN`: For GPT-4o inference.
    -   `Cloudinary Credentials`: (`cloud_name`, `api_key`, `api_secret`).
    -   `MongoDB Connection String`: Read/Write access to the Atlas cluster.
3.  **Python Libraries**:
    ```bash
    pip install pandas numpy requests scikit-learn nltk cloudinary pymongo[srv] google-colab
    ```

## 🚀 Usage Note
These notebooks are primarily designed to be run in **Google Colab** due to their heavy reliance on Google Drive for intermediate storage and the `google.colab` library. Ensure you update the file paths if running locally.
