# Configuration Guide for White-Label Project

This guide explains how to configure the project for your specific needs and branding.

## Quick Start

1. **Copy the example environment file:**
   ```bash
   cp .env.example .env
   ```

2. **Edit the `.env` file** and customize all values for your project

3. **Install dependencies and run:**
   ```bash
   pip install -r requirements.txt
   python app.py
   ```

## Configuration Parameters

### Project Branding

These parameters control how your project is named and displayed throughout the application.

| Parameter | Description | Example |
|-----------|-------------|---------|
| `PROJECT_NAME` | Technical project name (no spaces) | `MedTestApp` |
| `PROJECT_NAME_LOWER` | Lowercase version for URLs/paths | `medtestapp` |
| `PROJECT_NAME_DISPLAY` | Display name with spaces | `Med Test App` |
| `PROJECT_DESCRIPTION` | Short description of your app | `Application for medical testing` |
| `PROJECT_SUBJECT` | Subject area | `medicine` |
| `PROJECT_AUDIENCE` | Target audience | `medical students and professionals` |
| `PROJECT_EMAIL` | Support contact email | `support @yourdomain.com` |
| `PROJECT_REPO_URL` | GitHub repository URL | `https://github.com/user/repo` |
| `PROJECT_DOCS_URL` | Documentation website URL | `https://user.github.io/repo/` |
| `PROJECT_DEMO_URL` | Online demo URL | `https://medtestapp.vercel.app` |
| `PROJECT_COPYRIGHT` | Copyright holder name | `YourCompany` |

### Application Settings

| Parameter | Description | Default |
|-----------|-------------|---------|
| `SECRET_KEY` | Flask secret key (change in production!) | `dev-secret-key...` |
| `STORAGE_MODE` | Storage mode: `local`, `yandex`, `hybrid` | `hybrid` |
| `YANDEX_DISK_TOKEN` | Yandex.Disk OAuth token | *(empty)* |
| `YANDEX_DISK_PATH` | Path on Yandex.Disk | `{project}/data/test_cards.json` |
| `YANDEX_DISK_BACKUP_PATH` | Backup path on Yandex.Disk | `{project}/backups` |
| `LOCAL_DATA_PATH` | Local data file path | `data/test_cards.json` |
| `LOCAL_BACKUP_PATH` | Local backup directory | `backups` |
| `MAX_BACKUPS` | Maximum backups to keep | `50` |
| `BACKUP_ON_START` | Create backup on app start | `false` |
| `CARDS_PER_PAGE` | Cards per page in grid view | `20` |
| `SEARCH_DELAY` | Search delay in milliseconds | `500` |
| `DEFAULT_THEMES` | Default themes (comma-separated) | `Theme 1,Theme 2,...` |

## Example Configurations

### For Medical Testing App

```env
PROJECT_NAME="MedTestPro"
PROJECT_NAME_LOWER="medtestpro"
PROJECT_NAME_DISPLAY="Med Test Pro"
PROJECT_DESCRIPTION="Professional medical testing application"
PROJECT_SUBJECT="medicine"
PROJECT_AUDIENCE="medical students and healthcare professionals"
PROJECT_EMAIL="support @medtestpro.com"
PROJECT_REPO_URL="https://github.com/yourusername/medtestpro"
PROJECT_DOCS_URL="https://yourusername.github.io/medtestpro/"
PROJECT_DEMO_URL="https://medtestpro.vercel.app"
PROJECT_COPYRIGHT="MedTestPro Inc."
DEFAULT_THEMES="Anatomy,Physiology,Pharmacology,Pathology,Clinical Medicine"
```

### For Language Learning App

```env
PROJECT_NAME="LinguaTest"
PROJECT_NAME_LOWER="linguatest"
PROJECT_NAME_DISPLAY="Lingua Test"
PROJECT_DESCRIPTION="Language learning and testing platform"
PROJECT_SUBJECT="languages"
PROJECT_AUDIENCE="language learners and teachers"
PROJECT_EMAIL="hello @linguatest.com"
PROJECT_REPO_URL="https://github.com/yourusername/linguatest"
PROJECT_DOCS_URL="https://yourusername.github.io/linguatest/"
PROJECT_DEMO_URL="https://linguatest.vercel.app"
PROJECT_COPYRIGHT="LinguaTest Ltd."
DEFAULT_THEMES="Grammar,Vocabulary,Pronunciation,Listening,Reading"
```

### For IT Certification App

```env
PROJECT_NAME="ITCertPrep"
PROJECT_NAME_LOWER="itcertprep"
PROJECT_NAME_DISPLAY="IT Cert Prep"
PROJECT_DESCRIPTION="IT certification exam preparation"
PROJECT_SUBJECT="information technology"
PROJECT_AUDIENCE="IT professionals and students"
PROJECT_EMAIL="support @itcertprep.com"
PROJECT_REPO_URL="https://github.com/yourusername/itcertprep"
PROJECT_DOCS_URL="https://yourusername.github.io/itcertprep/"
PROJECT_DEMO_URL="https://itcertprep.vercel.app"
PROJECT_COPYRIGHT="IT Cert Prep LLC"
DEFAULT_THEMES="Networking,Security,Cloud,Databases,Programming"
```

## Yandex.Disk Integration

To enable cloud sync and backups:

1. Get OAuth token from Yandex.Disk
2. Set in `.env`:
   ```env
   YANDEX_DISK_TOKEN="your-oauth-token-here"
   STORAGE_MODE="hybrid"
   ```

## Deployment Notes

### Local Deployment
- Set `STORAGE_MODE=local` for local-only storage
- No Yandex token required

### Vercel Deployment
- Set `STORAGE_MODE=yandex` or `STORAGE_MODE=hybrid`
- Yandex token required for data persistence
- Configure environment variables in Vercel dashboard

## Customization Tips

1. **Themes**: Customize `DEFAULT_THEMES` for your subject area
2. **Difficulty Levels**: Can be modified in `config.py` if needed
3. **Branding Colors**: Update in `public/static/css/styles.css`
4. **Logo/Icon**: Change the icon class in `templates/base.html` (currently `fa-graduation-cap`)

## Support

For questions and support, contact: {{PROJECT_EMAIL}}
