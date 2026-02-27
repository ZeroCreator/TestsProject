# Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Step 1: Copy Environment Template

```bash
cp .env.example .env
```

### Step 2: Configure Your Project

Edit the `.env` file and set your project details:

```bash
# Minimum required configuration
PROJECT_NAME="MyTestApp"
PROJECT_NAME_DISPLAY="My Test App"
PROJECT_DESCRIPTION="Application for testing and learning"
PROJECT_SUBJECT="your subject"
PROJECT_EMAIL="support @yourdomain.com"
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python app.py
```

Open your browser to: **http://localhost:5001**

---

## 🎯 Optional: Use the Setup Wizard

Instead of manually editing `.env`, you can use the interactive wizard:

```bash
python setup.py
```

The wizard will:
- Ask for your project information
- Generate a personalized `.env` file
- Provide next steps

---

## 📋 Common Configurations

### For Medical Testing
```env
PROJECT_NAME="MedTestPro"
PROJECT_NAME_DISPLAY="Med Test Pro"
PROJECT_DESCRIPTION="Medical exam preparation"
PROJECT_SUBJECT="medicine"
PROJECT_AUDIENCE="medical students"
DEFAULT_THEMES="Anatomy,Physiology,Pharmacology"
```

### For Language Learning
```env
PROJECT_NAME="LinguaTest"
PROJECT_NAME_DISPLAY="Lingua Test"
PROJECT_DESCRIPTION="Language learning platform"
PROJECT_SUBJECT="languages"
PROJECT_AUDIENCE="language learners"
DEFAULT_THEMES="Vocabulary,Grammar,Listening"
```

### For IT Certification
```env
PROJECT_NAME="ITCertPrep"
PROJECT_NAME_DISPLAY="IT Cert Prep"
PROJECT_DESCRIPTION="IT certification training"
PROJECT_SUBJECT="information technology"
PROJECT_AUDIENCE="IT professionals"
DEFAULT_THEMES="Networking,Security,Cloud"
```

---

## 📖 Next Steps

1. **Add Your First Cards**
   - Click "Добавить вопрос" (Add Question)
   - Fill in question, answer, and explanation
   - Choose difficulty level

2. **Customize Themes**
   - Edit `DEFAULT_THEMES` in `.env`
   - Restart the application
   - New themes will be available

3. **Configure Cloud Backup** (Optional)
   - Get Yandex.Disk OAuth token
   - Set `YANDEX_DISK_TOKEN` in `.env`
   - Set `STORAGE_MODE="hybrid"`

4. **Deploy Online** (Optional)
   - See `SALES_GUIDE.md` for deployment instructions
   - Supports Vercel, Docker, and traditional servers

---

## 🆘 Need Help?

- **Configuration**: See `CONFIGURATION.md`
- **Sales & Deployment**: See `SALES_GUIDE.md`
- **User Documentation**: See `docs/` folder
- **Summary**: See `WHITE_LABEL_SUMMARY.md`

---

## 📞 Support

Email: {{PROJECT_EMAIL}}
Documentation: {{PROJECT_DOCS_URL}}
