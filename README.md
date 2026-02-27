# {{PROJECT_NAME}}

**Application for Testing and Learning**

{{PROJECT_NAME}} helps students and professionals effectively prepare for exams and test their knowledge.

___
## ✨ Features

- ✅ **Add Cards** with questions, answers, and explanations
- ✅ **Two View Modes**: classic grid and interactive card stack
- ✅ **Smart Filters** by themes, difficulty, and versions
- ✅ **Search** across all cards
- ✅ **Import/Export** to Excel for sharing questions
- ✅ **Cloud Sync** with Yandex.Disk for access from different devices

___
## 🚀 Quick Start

### Option 1: Local Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/{{PROJECT_NAME_LOWER}}.git

# Navigate to the project folder
cd {{PROJECT_NAME_LOWER}}

# Copy the environment file
cp .env.example .env

# Edit .env and configure for your project

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```
Open your browser and go to: http://localhost:5001

### Option 2: Online Version

Visit: {{PROJECT_DEMO_URL}}

___
## 📖 Documentation

Full user documentation is available at:

🌐 Documentation [{{PROJECT_NAME}}]({{PROJECT_DOCS_URL}})

In the documentation you will find:

* 📝 Detailed usage instructions<br>
* 🎯 Tips for effective learning<br>
* 🔧 Guide for import/export data<br>
* ❓ Answers to frequently asked questions<br>

## Running Documentation Locally

You can run the documentation locally for viewing and editing:

```bash
# Install mkdocs and required extensions
pip install mkdocs mkdocs-material

# Run the local documentation server
mkdocs serve

# Open your browser at: http://localhost:8000
```

## Building Documentation

To build the documentation for publication:

```bash
# Build HTML version to site/ folder
mkdocs build

# Deploy to GitHub Pages
mkdocs gh-deploy
```
___
## 🤝 Contributing

If you find a bug or have suggestions for improvement:

1. Create an Issue on GitHub
2. Or write to email: {{PROJECT_EMAIL}}

___
## 📄 License
THIS SOFTWARE IS PROVIDED FOR FAMILIARIZATION ONLY. See LICENSE file for details.

___
## 👥 For Whom This Application?

* **Students** - for exam preparation<br>
* **Teachers** - for creating test assignments<br>
* **Professionals** - for refreshing knowledge<br>
* **Anyone learning {{PROJECT_SUBJECT}}** - for self-assessment<br>

___
*Application created with ❤️ for the {{PROJECT_AUDIENCE}} community*

___
## ⚙️ Configuration

All project-specific settings are configured in the `.env` file. Copy `.env.example` to `.env` and customize:

```bash
# Project branding
PROJECT_NAME="YourProjectName"
PROJECT_NAME_DISPLAY="Your Project Name"
PROJECT_DESCRIPTION="Application for testing and learning"
PROJECT_SUBJECT="your subject area"
PROJECT_AUDIENCE="students and professionals"
PROJECT_EMAIL="support @yourdomain.com"

# Application settings
SECRET_KEY="your-secret-key"
STORAGE_MODE="hybrid"
```

See `.env.example` for all available options.
