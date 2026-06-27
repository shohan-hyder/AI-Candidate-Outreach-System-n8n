# AI Candidate Outreach System

<p align="center">
  <img src="https://coresg-normal.trae.ai/api/ide/v1/text-to-image?prompt=A%20clean%2C%20modern%20n8n%20workflow%20diagram%20with%20nodes%20showing%20AI%20candidate%20outreach%20process%20including%20Google%20Drive%2C%20LinkedIn%20scraping%2C%20AI%20analysis%2C%20and%20email%20sending%2C%20light%20background%2C%20professional&image-size=square-hd" alt="AI Candidate Outreach System" width="400">
</p>

An n8n workflow that automates the candidate outreach process using AI to analyze resumes, scrape LinkedIn profiles, and send personalized emails.

## Features

- **Resume Parsing**: Extracts text from candidate resumes (PDF format)
- **LinkedIn Scraping**: Uses Apify to scrape candidate LinkedIn profiles
- **AI-Powered Matching**: Analyzes candidates against job requirements using LLMs via Groq
- **Personalized Emails**: Generates customized outreach emails
- **Google Sheets Logging**: Tracks all outreach attempts and decisions
- **Gmail Integration**: Sends emails directly from your Gmail account

## Workflow Flow Diagram

```mermaid
graph TD
    A[Manual Trigger] --> B[Download CSV File<br>from Google Drive]
    B --> C[Extract Info from CSV]
    C --> D[Process One Candidate<br>at a Time]
    
    D --> E[Search for Resume<br>in Google Drive]
    E --> F[Download Resume PDF]
    F --> G[Extract Resume Text]
    G --> H[Scrape LinkedIn Profile<br>via Apify]
    
    H --> I[Check Scrape Status]
    I -->|Succeeded| J[Get LinkedIn Data]
    I -->|Pending| K[Wait 5 Seconds]
    K --> I
    
    J --> L[Normalize LinkedIn Data<br>with LLM]
    L --> M[Download Job Description<br>from Google Drive]
    M --> N[Extract Job Description Text]
    
    N --> O[Merge All Data]
    O --> P[AI Match Analysis<br>Score Candidate]
    P --> Q{Decision:<br>Send Email?}
    
    Q -->|Yes| R[Generate Personalized Email]
    Q -->|No| S[Log Failed Attempt<br>to Google Sheets]
    
    R --> T[Send Email via Gmail]
    T --> U[Log Success<br>to Google Sheets]
    
    U --> D
    S --> D
```

## Prerequisites

1. **n8n** - Download and install from [n8n.io](https://n8n.io/)
2. **Groq Account** - For LLM access (free tier available)
3. **Apify Account** - For LinkedIn profile scraping
4. **Google Cloud Account** - For Google Drive and Google Sheets APIs
5. **Gmail Account** - For sending emails

## Setup Instructions

### Step 1: Import the Workflow

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select `AI Candidate Outreach System.json`

### Step 2: Configure Credentials

You need to set up the following credentials in n8n:

#### 1. Groq API
- Go to **Credentials** → **Add Credential** → Select "Groq API"
- Enter your Groq API key (get one from [console.groq.com](https://console.groq.com/))

#### 2. Google Drive OAuth2 API
- Go to **Credentials** → **Add Credential** → Select "Google Drive OAuth2 API"
- Follow the OAuth2 flow to connect your Google account

#### 3. Google Sheets OAuth2 API
- Go to **Credentials** → **Add Credential** → Select "Google Sheets OAuth2 API"
- Follow the OAuth2 flow to connect your Google account

#### 4. Gmail OAuth2 API
- Go to **Credentials** → **Add Credential** → Select "Gmail OAuth2 API"
- Follow the OAuth2 flow to connect your Gmail account

#### 5. HTTP Query Auth (for Apify)
- Go to **Credentials** → **Add Credential** → Select "HTTP Query Auth"
- Set the parameter name to `token`
- Enter your Apify API token (get one from [console.apify.com](https://console.apify.com/))

### Step 3: Configure File Paths/IDs

Update the following nodes with your own file/document IDs:

1. **Download CSV File** - Update the file ID to your candidate list CSV
2. **Download the job requirement PDF** - Update the file ID to your job description PDF
3. **Success Logging in Google Sheets** - Update the spreadsheet ID to your outreach log
4. **Failed Logging in Google Sheets** - Update the spreadsheet ID to your outreach log

### Step 4: Prepare Your Files

1. **Candidate List CSV** - Should have columns:
   - `Candidate Name`
   - `Resume File` (filename in Google Drive)
   - `LinkedIn URL`

2. **Job Description PDF** - Upload to Google Drive

3. **Candidate Resumes** - Upload all resumes to Google Drive

## How It Works

1. **Manual Trigger**: Start the workflow manually
2. **Download & Extract CSV**: Reads the candidate list from Google Drive
3. **Batch Processing**: Processes candidates one at a time
4. **Download Resume**: Gets the candidate's resume from Google Drive
5. **Extract Resume Text**: Parses the PDF resume
6. **Scrape LinkedIn**: Uses Apify to scrape the candidate's LinkedIn profile
7. **Normalize Data**: Structures LinkedIn data using LLM
8. **Download Job Description**: Reads the job requirements PDF
9. **Merge Data**: Combines all candidate information
10. **AI Match Analysis**: Scores the candidate against job requirements
11. **Decision Check**: Determines if the candidate should be contacted
12. **Generate Email**: Creates a personalized outreach email
13. **Send Email**: Sends the email via Gmail
14. **Log Results**: Writes to Google Sheets

## Customization

You can customize:
- LLM models used in the Groq nodes
- Prompts in the LLM Chain nodes
- Email templates
- Scoring thresholds

## Troubleshooting

- **LinkedIn Scraping Fails**: Check your Apify API token and ensure the actor is available
- **Google Drive Errors**: Verify your OAuth credentials and file permissions
- **LLM Issues**: Check your Groq API key and rate limits

## License

MIT
