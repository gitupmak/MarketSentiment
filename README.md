# Market Sentiment Analyzer with MLflow Integration

A LangChain-powered pipeline that analyzes market sentiment for companies using real-time news data and Azure OpenAI, with complete MLflow tracking and monitoring.

## Features

- **Company Analysis**: Input company name, automatically extract stock symbol
- **Real-time News**: Fetch latest financial news using Tavily API
- **AI-Powered Sentiment**: Azure OpenAI GPT-4o-mini for comprehensive sentiment analysis
- **MLflow Integration**: Complete tracking, logging, and version control
- **Structured Output**: JSON format with detailed insights

## Setup Instructions

### 1. Prerequisites

- Python 3.8+
- Azure OpenAI account with API access
- Tavily API key for news search
- MLflow server (local or remote)

### 2. Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd market-sentiment-analyzer

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Environment Configuration

Create a `.env` file in the project root:

```env
# Azure OpenAI Configuration
AZURE_OPENAI_API_KEY=your_azure_openai_api_key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_VERSION=2024-02-15-preview
AZURE_OPENAI_DEPLOYMENT_NAME=your-gpt4-deployment-name

# Tavily API Configuration
TAVILY_API_KEY=your_tavily_api_key

# MLflow Configuration (optional, defaults to localhost:5000)
MLFLOW_TRACKING_URI=http://localhost:5000
```

### 4. Azure OpenAI Setup

1. **Create Azure OpenAI Resource**:
   - Go to Azure Portal → Create Resource → Azure OpenAI
   - Choose your subscription and resource group
   - Select a supported region

2. **Deploy GPT-4o Model**:
   - Navigate to Azure OpenAI Studio
   - Go to Deployments → Create new deployment
   - Select GPT-40 or GPT-4o-mini model
   - Set deployment name (use this in AZURE_OPENAI_DEPLOYMENT_NAME)

3. **Get API Credentials**:
   - Copy API key from Keys and Endpoint section
   - Copy endpoint URL
   - Note the API version

### 5. Tavily API Setup

1. **Sign up for Tavily**:
   - Visit [Tavily.com](https://tavily.com)
   - Create account and get API key
   - Add key to `.env` file

### 6. MLflow Setup

#### Option A: Local MLflow Server
```bash
# Install MLflow (included in requirements.txt)
pip install mlflow

# Start MLflow server
mlflow server --host 0.0.0.0 --port 5000
```

#### Option B: Remote MLflow Server
```bash
# Set your remote MLflow URI in .env
MLFLOW_TRACKING_URI=https://your-mlflow-server.com
```

# Usage
## Jupyter Notebook Usage
The complete implementation is provided in a single Jupyter notebook: **assignment-1-MarketSentiment.ipynb**

### Quick Start with Notebook

**Open the notebook:**

bash   jupyter notebook assignment-1-MarketSentiment.ipynb

**Run all cells sequentially to:**

Import dependencies and configure environment
Initialize the MarketSentimentAnalyzer
Test individual components
Run sample analyses

## MLflow Monitoring

### Accessing MLflow UI

1. **Start MLflow UI**:
   ```bash
   mlflow ui --host 0.0.0.0 --port 5000
   ```

2. **Open in browser**: http://localhost:5000

### Tracked Metrics and Parameters

**Parameters Logged**:
- `company_name`: Input company name
- `max_articles`: Number of articles analyzed
- `extracted_stock_code`: Generated stock symbol
- `sentiment`: Analysis result (Positive/Negative/Neutral)
- `prompt_version`: Hash of prompt template
- `model_deployment`: Azure OpenAI deployment name
- `article_titles`: List of analyzed article titles

**Metrics Logged**:
- `articles_fetched`: Number of articles retrieved
- `confidence_score`: AI confidence in sentiment analysis

**Artifacts Logged**:
- `formatted_news_content.txt`: Raw news content analyzed
- `sentiment_analysis_result.json`: Complete analysis results

### Experiment Tracking

All runs are tracked under the experiment: `market-sentiment-analyzer`

## Dependencies

```txt
langchain==0.1.0
langchain-openai==0.0.5
mlflow==2.9.0
python-dotenv==1.0.0
requests==2.31.0
pandas==2.1.4
pydantic==1.10.13
```

## 🔧 Configuration

### Customizing Analysis

```python
# Custom prompt template
analyzer = MarketSentimentAnalyzer()
# Modify the prompt in _create_sentiment_chain method

# Custom news sources
# Extend NewsFetcher class to add more news APIs

# Custom company symbol mapping
# Update StockSymbolExtractor.company_symbols dictionary
```

### MLflow Configuration

```python
CONFIG = {
    "MLFLOW_TRACKING_URI": "http://localhost:5000",
    "MLFLOW_EXPERIMENT_NAME": "market-sentiment-analyzer"
}
```

## Output Format

### Sample JSON Output

```json
{
  "company_name": "Microsoft Corporation",
  "stock_code": "MSFT",
  "newsdesc": "Microsoft reported strong quarterly earnings with 15% revenue growth and announced expanded AI partnerships with OpenAI.",
  "sentiment": "Positive",
  "people_names": ["Satya Nadella"],
  "places_names": ["Redmond"],
  "other_companies_referred": ["OpenAI", "Amazon", "Google"],
  "related_industries": ["Cloud Computing", "Artificial Intelligence", "Software"],
  "market_implications": "Strong earnings and AI partnerships position Microsoft well for continued growth. The expanded AI capabilities could drive significant market share gains in enterprise software.",
  "confidence_score": 0.85,
  "metadata": {
    "run_id": "abc123...",
    "articles_analyzed": 3,
    "analysis_timestamp": "2025-01-15T10:30:00",
    "prompt_version": "v2.1.0"
  }
}
```

## Troubleshooting

### Common Issues

1. **Azure OpenAI Connection**:
   ```
   Error: Authentication failed
   Solution: Check API key and endpoint in .env file
   ```

2. **Tavily API Limit**:
   ```
   Error: Rate limit exceeded
   Solution: Reduce max_articles or upgrade Tavily plan
   ```

3. **MLflow Connection**:
   ```
   Error: Connection refused
   Solution: Start MLflow server: mlflow ui --port 5000
   ```

### Debug Mode

```python
import logging
logging.basicConfig(level=logging.DEBUG)

# Run with debug logging
analyzer = MarketSentimentAnalyzer()

```
