# 🍽️ Structure Unstructured Restaurant Data with an LLM

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![IBM](https://img.shields.io/badge/IBM-watsonx.ai-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![GenAI](https://img.shields.io/badge/Generative_AI-8A2BE2?style=for-the-badge)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)

## 📌 Overview

This project demonstrates how Large Language Models (LLMs) can transform unstructured restaurant descriptions into structured, machine-readable JSON datasets.

The pipeline combines Generative AI, prompt engineering, schema-based validation, automated error correction, and batch processing to extract meaningful information from natural language text.

The structured dataset can support downstream applications such as recommendation systems, semantic search, restaurant analytics, and Retrieval-Augmented Generation (RAG).

## 🎯 Problem Statement

Restaurant information is frequently available in unstructured formats such as reviews, travel guides, blogs, and descriptive paragraphs.

Extracting relevant information manually is time-consuming and can introduce inconsistencies.

This project develops an automated workflow that converts restaurant descriptions into standardized JSON records using LLMs and predefined data schemas.

## 🚀 Objectives

- Transform unstructured text into structured JSON.
- Extract restaurant information using Large Language Models.
- Design effective prompts for information extraction.
- Implement schema validation using Pydantic.
- Automatically repair invalid JSON responses.
- Process multiple restaurant descriptions using batch iteration.
- Generate reusable datasets for downstream AI applications.

## 🏗️ System Architecture

![System Architecture](assets/system_architecture.png)

### Architecture Components

| Component | Responsibility |
|-----------|----------------|
| Input Data | Stores unstructured restaurant descriptions |
| Text Preprocessing | Separates restaurant descriptions into individual paragraphs |
| Prompt Engineering | Defines extraction instructions and output requirements |
| IBM watsonx.ai | Provides LLM inference capabilities |
| Information Extraction | Generates structured restaurant information |
| Pydantic Validator | Checks JSON structure, required fields and data types |
| Auto-Repair Module | Attempts to correct invalid responses |
| Batch Processing | Processes multiple restaurant descriptions |
| JSON Storage | Saves validated restaurant records |

## 🔄 Data Processing Workflow

1. Load the California Culinary Map text dataset.
2. Split the text into individual restaurant descriptions.
3. Define a structured restaurant schema using Pydantic.
4. Generate extraction prompts.
5. Submit restaurant descriptions to the LLM.
6. Validate generated JSON responses.
7. Repair invalid responses using validation feedback.
8. Collect validated restaurant records.
9. Assign unique item identifiers.
10. Export the processed dataset into a JSON file.

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| IBM watsonx.ai | Foundation model inference |
| Large Language Models | Information extraction |
| Pydantic | Schema definition and data validation |
| JSON | Structured data storage |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive development |
| IBM Skills Network Labs | Development environment |

## 📂 Project Structure

```text
LLM-Based-Restaurant-Data-Extraction/
│
├── assets/
│   ├── system_architecture.png
│   ├── data_loading.png
│   ├── text_preprocessing.png
│   ├── json_generation.png
│   ├── schema_validation.png
│   ├── batch_processing.png
│   └── final_output.png
│
├── data/
│   └── California-Culinary-Map.txt
│
├── output/
│   └── structured_restaurant_data.json
│
├── restaurant_data_extraction.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 📊 Dataset

The project uses the California Culinary Map dataset, which contains restaurant descriptions written in natural language.

The descriptions provide information about restaurant characteristics, dining experiences, pricing, and other relevant attributes.

| Attribute | Details |
|-----------|---------|
| Dataset | California Culinary Map |
| Input Format | TXT |
| Data Type | Unstructured Text |
| Processing Method | LLM-Based Information Extraction |
| Validation Method | Pydantic Schema Validation |
| Output Format | JSON |

## 💡 Key Features

### 1. Unstructured Data Processing

Loads raw text and separates restaurant descriptions into individual records for independent processing.

### 2. LLM-Based Information Extraction

Uses foundation models through IBM watsonx.ai to interpret restaurant descriptions and extract relevant attributes.

### 3. Prompt Engineering

Uses structured instructions, examples, and schema definitions to guide the model toward consistent JSON generation.

### 4. Schema-Based Validation

Pydantic validates generated responses against predefined requirements, including:

- Required fields
- Data types
- JSON structure
- Schema constraints

### 5. Automated JSON Repair

When a generated response fails validation, the pipeline uses the validation error to request a corrected response from the LLM.

A maximum of three repair attempts prevents infinite retry loops. Unresolved records are tracked for review.

### 6. Batch Processing

Iterates through restaurant descriptions and displays processing progress at regular intervals.

### 7. Structured Data Export

Validated records receive unique item identifiers and are exported into a JSON file for future processing.

## ⚙️ Installation and Setup

### Step 1 — Clone the Repository

```bash
git clone https://github.com/ANUKSHA2004/LLM-Based-Restaurant-Data-Extraction.git

cd LLM-Based-Restaurant-Data-Extraction
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3 — Activate the Environment

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### Step 4 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5 — Configure IBM watsonx.ai

Configure the required IBM watsonx.ai credentials, service URL, project ID, and model access.

Keep credentials outside the repository.

### Step 6 — Launch Jupyter Notebook

```bash
jupyter lab
```

Open the notebook and execute the cells sequentially.

Update the dataset and output paths if using the folder structure shown above.

## 🧪 Implementation and Results

### Step 1 — Data Loading

The raw restaurant dataset is loaded and inspected to understand its structure.

![Data Loading](assets/data_loading.png)

### Step 2 — Text Preprocessing

Restaurant descriptions are separated into individual paragraphs using Python string operations.

![Text Preprocessing](assets/text_preprocessing.png)

### Step 3 — Structured JSON Generation

The LLM extracts restaurant attributes according to the supplied prompt and schema.

![JSON Generation](assets/json_generation.png)

### Step 4 — Schema Validation

Generated responses are checked against the Pydantic Restaurant model.

![Schema Validation](assets/schema_validation.png)

### Step 5 — Batch Processing

The extraction and validation workflow is applied to the restaurant dataset.

![Batch Processing](assets/batch_processing.png)

### Step 6 — Final JSON Output

Validated restaurant records are assigned unique identifiers and exported.

![Final Output](assets/final_output.png)

## 📝 Example Data Transformation

The following example illustrates the intended transformation.

### Unstructured Input

```text
The Golden Spoon is an Italian restaurant located in
San Francisco. It is known for its handmade pasta,
friendly service and traditional wood-fired pizzas.
The restaurant offers a comfortable dining atmosphere.
Price range: $$$
```

### Illustrative Structured Output

```json
{
    "itemId": 1000001,
    "name": "The Golden Spoon",
    "location": "San Francisco",
    "cuisine": "Italian",
    "price_range": "$$$",
    "highlights": [
        "Handmade pasta",
        "Wood-fired pizzas",
        "Friendly service",
        "Comfortable dining atmosphere"
    ],
    "shortcomings": []
}
```

The actual output fields follow the Restaurant schema defined in the notebook.

## 🔍 Data Quality Management

| Challenge | Implemented Approach |
|-----------|----------------------|
| Unstructured text | LLM-based extraction |
| Inconsistent response formats | Schema-guided prompting |
| Invalid JSON | Automated repair attempts |
| Incorrect data types | Pydantic validation |
| Temporary inference failures | Retry mechanism |
| Unresolved records | Failed record tracking |
| Record identification | Unique item IDs |

Schema validation checks structural correctness. Extracted information still requires factual verification against the original descriptions.

## 🌐 Real-World Applications

- AI-powered restaurant recommendation systems
- Intelligent food discovery platforms
- Retrieval-Augmented Generation (RAG)
- Semantic search engines
- Automated information extraction
- Restaurant business intelligence
- Knowledge graph generation
- Data preparation for machine learning
- Intelligent document processing

## 🔮 Future Enhancements

- Integration with vector databases
- Semantic similarity-based recommendations
- Multimodal restaurant information extraction
- Streamlit-based interactive dashboard
- REST API development using FastAPI
- Parallel processing for large datasets
- Extraction accuracy evaluation
- Automated duplicate detection
- Cost and token usage monitoring
- Database integration using PostgreSQL

## 📚 Learning Outcomes

- Working with IBM watsonx.ai foundation models.
- Applying Generative AI to data engineering.
- Designing structured extraction prompts.
- Implementing Pydantic data models.
- Handling LLM-generated JSON responses.
- Developing automated validation and correction workflows.
- Preparing structured datasets for downstream AI applications.

## 📖 Acknowledgements

This project was developed as part of a hands-on Generative AI learning lab through IBM Skills Network Labs and Coursera.

## 👩‍💻 Author

**Anuksha K**

M.Tech — Data Science

Areas of Interest: Artificial Intelligence, Generative AI,
Machine Learning, Natural Language Processing and Data Engineering.

---

⭐ If you find this project useful, consider starring the repository.
