# E-commerce Product Description Generator

A comprehensive system that uses AI to generate SEO-optimized product descriptions for e-commerce platforms. Built with Streamlit frontend, Flask backend, and Google's Gemini API.

## 🚀 Features

- **AI-Powered Content Generation**: Uses Google's Gemini API for intelligent product descriptions
- **SEO Optimization**: Generates SEO-friendly titles, meta descriptions, and keyword suggestions
- **Product Data Integration**: Fetches product data from demo store APIs
- **Interactive UI**: Modern Streamlit interface with real-time preview
- **Export Functionality**: Download generated content as JSON or text files
- **Customizable Generation**: Multiple tone, length, and audience options
- **Image Processing**: Automatic image analysis and alt-text generation

## 📁 Project Structure
ecommerce-product-generator/
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── gemini_service.py
│   │   └── product_service.py
│   ├── utils/
│   │   ├── __init__.py
│   │   └── image_processor.py
│   └── requirements.txt
├── frontend/
│   ├── streamlit_app.py
│   ├── requirements.txt
│   └── components/
│       ├── __init__.py
│       └── ui_components.py
├── data/
│   └── sample_products.json
├── .env.example
└── README.md

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Google Gemini API key ([Get it here](https://makersuite.google.com/app/apikey))
- Internet connection for product data fetching

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd ecommerce-product-generator
```

### Step 2: Environment Variables
Create a `.env` file in the root directory and add your Gemini API key:
```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### Step 3: Backend Setup
Open a terminal and set up the backend:
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
pip install -r requirements.txt
python app.py
```
The Flask backend will start running on `http://127.0.0.1:5000`.

### Step 4: Frontend Setup
Open a new terminal and set up the frontend:
```bash
cd frontend
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
pip install -r requirements.txt
streamlit run streamlit_app.py
```
The Streamlit app will open in your browser at `http://localhost:8501`.

## ⚙️ Configuration
You can adjust additional configurations in the backend `config.py` file if you want to modify default settings.

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is licensed under the MIT License.
