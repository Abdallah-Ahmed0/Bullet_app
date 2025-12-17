# Bullet App - Social Media Digest Workflow

A comprehensive n8n workflow that monitors multiple social media platforms and news sources to create a daily digest of important events, trending topics, and viral content. The workflow uses AI to analyze and synthesize social media signals into a readable summary delivered via email, Discord, and Telegram.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Workflow Structure](#workflow-structure)
- [Configuration](#configuration)
- [Setup Instructions](#setup-instructions)
- [How to Use](#how-to-use)
- [Node Descriptions](#node-descriptions)
- [Error Handling](#error-handling)
- [Customization](#customization)

## 🎯 Overview

The Bullet App workflow automatically:
1. **Collects** social media signals from multiple platforms (Twitter/X, Facebook, Reddit, YouTube, Tavily Search)
2. **Processes** and deduplicates the collected data
3. **Analyzes** the content using Google Gemini AI to identify important events
4. **Synthesizes** a human-readable daily digest
5. **Delivers** notifications via Gmail, Discord, and Telegram

The workflow focuses on:
- Viral content from verified accounts and public figures
- Major trending topics on social media
- Important announcements from celebrities or influencers
- Significant events getting widespread attention
- Breaking news and important updates

## 🏗️ Architecture

### Workflow Flow

```
Manual Trigger
    ↓
Workflow Configuration (Set Variables)
    ↓
    ├─→ Search X (Twitter)
    ├─→ Search Facebook
    ├─→ Search Reddit
    ├─→ Get YouTube Videos
    └─→ Search Tavily (News)
    ↓
Merge (Combine all signals)
    ↓
Format Signals for Analysis (JavaScript Code)
    ↓
EVENT SYNTHESIZER (AI Agent with Google Gemini)
    ├─→ News Output Parser (Structured Output)
    └─→ Google Gemini Model (AI Processing)
    ↓
    ├─→ Send Gmail Notification
    ├─→ Send Discord Notification
    └─→ Send Telegram Notification

Error Handler Trigger
    ↓
Format Error Alert
    ↓
Backup Notification Handler
```

### Key Components

1. **Data Collection Layer**: Multiple nodes querying different social media APIs
2. **Data Processing Layer**: JavaScript code node that formats and deduplicates signals
3. **AI Analysis Layer**: Google Gemini model with structured output parser
4. **Notification Layer**: Multiple channels for delivering the digest
5. **Error Handling**: Comprehensive error tracking and backup notifications

## ✨ Features

- **Multi-Platform Monitoring**: Aggregates data from Twitter/X, Facebook, Reddit, YouTube, and news sources
- **AI-Powered Analysis**: Uses Google Gemini 2.0 Flash to intelligently curate and summarize events
- **Smart Deduplication**: Removes duplicate content across platforms
- **Engagement Scoring**: Prioritizes content based on virality scores and engagement metrics
- **Multi-Channel Delivery**: Sends notifications via Gmail, Discord, and Telegram
- **Error Resilience**: Built-in error handling with backup notification system
- **Configurable**: Easy-to-modify search queries, time windows, and notification settings
- **Structured Output**: Returns both structured JSON and human-readable digest

## 📦 Prerequisites

### Required n8n Credentials

1. **Google Gemini API** (`googlePalmApi`)
   - API key for Google Gemini/Palm API
   - Used for AI analysis and synthesis

2. **Twitter/X OAuth2** (`twitterOAuth2Api`)
   - OAuth2 credentials for Twitter/X API
   - Used to search Twitter for trending content

3. **Facebook Graph API** (`facebookGraphApi`)
   - Access token for Facebook Graph API
   - Used to fetch Facebook feed data

4. **YouTube OAuth2** (`youTubeOAuth2Api`)
   - OAuth2 credentials for YouTube Data API
   - Used to search for trending videos

5. **Tavily API** (`tavilyApi`)
   - API key for Tavily Search API
   - Used for news and web search

6. **Gmail OAuth2** (`gmailOAuth2`)
   - OAuth2 credentials for Gmail
   - Used to send email notifications

7. **Discord Webhook** (`discordWebhookApi`)
   - Webhook URL for Discord
   - Used to send Discord messages

8. **Telegram API** (`telegramApi`)
   - Bot token for Telegram
   - Used to send Telegram messages

### Required APIs

- Twitter/X API v2
- Facebook Graph API v18.0
- YouTube Data API v3
- Tavily Search API
- Google Gemini API

## 🔧 Workflow Structure

### Main Nodes

1. **When clicking 'Execute workflow'** (Manual Trigger)
   - Entry point for manual execution

2. **Workflow Configuration** (Set Node)
   - Configures workflow parameters:
     - `notificationChannel`: "gmail, slack, discord, telegram"
     - `notificationRecipient`: Email address for notifications
     - `timeWindow`: "last 24 hours"
     - `searchQuery`: Search terms for content discovery

3. **Search Nodes** (5 parallel nodes)
   - **Search X (Twitter)**: Searches for verified account posts
   - **Search Facebook**: Fetches feed from Facebook Graph API
   - **Search Reddit**: Searches Reddit for trending posts
   - **Get a video** (YouTube): Searches for trending videos
   - **Search** (Tavily): Searches news and web sources

4. **Merge** Node
   - Combines all collected signals from different sources

5. **Format Signals for Analysis** (Code Node)
   - Processes and normalizes data from different platforms
   - Deduplicates content
   - Calculates engagement metrics and virality scores
   - Formats data for AI analysis

6. **EVENT SYNTHESIZER** (AI Agent)
   - Uses Google Gemini to analyze and synthesize events
   - Creates structured output with events array
   - Generates human-readable notification body

7. **News Output Parser** (Structured Output Parser)
   - Validates and structures AI output
   - Ensures proper JSON schema compliance

8. **Google Gemini Model** (Language Model)
   - AI model for content analysis
   - Model: `models/gemini-2.0-flash-exp`
   - Temperature: 0.4

9. **Notification Nodes** (3 parallel nodes)
   - **Send Gmail Notification**: Sends email digest
   - **Send Discord Notification**: Sends Discord message
   - **Send Telegram Notification**: Sends Telegram message

10. **Error Handler** (Error Trigger)
    - Catches workflow errors
    - Formats error alerts
    - Sends backup notifications

## ⚙️ Configuration

### Workflow Configuration Parameters

Edit the "Workflow Configuration" node to customize:

- **notificationChannel**: Comma-separated list of channels (gmail, slack, discord, telegram)
- **notificationRecipient**: Email address for notifications (default: `your-email@example.com`)
- **timeWindow**: Time range for content collection (default: "last 24 hours")
- **searchQuery**: Search terms (default: "trending OR viral OR public figures OR celebrities OR influencers OR breaking news OR major announcement OR important update")

### Search Node Configurations

#### Twitter/X Search
- **Query**: `(from:verified OR from:public_figure) (trending OR viral OR important OR announcement) -filter:retweets`
- Focuses on verified accounts and public figures

#### Facebook Search
- **API Version**: v18.0
- **Edge**: `me/feed`
- **Fields**: id, message, created_time, from, likes, comments, shares

#### Reddit Search
- **Location**: allReddit
- **Keyword**: "trending OR viral OR public figure OR celebrity OR important announcement OR major news"
- **Limit**: 50 posts
- **Sort**: hot

#### YouTube Search
- **Resource**: video
- **Limit**: 30 videos
- **Published After**: Last 24 hours
- **Query**: "trending OR viral OR celebrity OR public figure OR important announcement OR breaking news"
- **Order**: viewCount

#### Tavily Search
- **Query**: "breaking news OR major incident OR disaster OR outage OR explosion OR earthquake OR conflict OR cyberattack"
- **Time Range**: day

### AI Model Configuration

- **Model**: `models/gemini-2.0-flash-exp`
- **Temperature**: 0.4 (balanced creativity and accuracy)
- **System Message**: Comprehensive prompt for social media digest curation

### Notification Configuration

#### Gmail
- **Recipient**: `your-email@example.com` (Update this with your email)
- **Subject**: "📱 Your Daily Social Media Digest - [Date]"
- **Format**: Text email

#### Discord
- **Content**: Markdown-formatted message
- **Webhook**: Configured via Discord Webhook credentials

#### Telegram
- **Chat ID**: `YOUR_TELEGRAM_CHAT_ID` (Update this with your chat/channel ID)
- **Format**: Markdown text
- **Bot**: Configured via Telegram API credentials

## 🚀 Setup Instructions

### 1. Import the Workflow

1. Open your n8n instance
2. Click "Workflows" → "Import from File"
3. Select `bullet_app.json`
4. The workflow will be imported with all nodes

### 2. Configure Credentials

Set up the following credentials in n8n:

1. **Google Gemini API**
   - Go to Google Cloud Console
   - Enable Gemini API
   - Create API key
   - Add as `googlePalmApi` credential in n8n

2. **Twitter/X OAuth2**
   - Create Twitter Developer account
   - Create OAuth2 app
   - Add credentials as `twitterOAuth2Api`

3. **Facebook Graph API**
   - Create Facebook App
   - Generate access token
   - Add as `facebookGraphApi` credential

4. **YouTube OAuth2**
   - Enable YouTube Data API v3
   - Create OAuth2 credentials
   - Add as `youTubeOAuth2Api`

5. **Tavily API**
   - Sign up at Tavily.com
   - Get API key
   - Add as `tavilyApi` credential

6. **Gmail OAuth2**
   - Enable Gmail API
   - Create OAuth2 credentials
   - Add as `gmailOAuth2` credential

7. **Discord Webhook**
   - Create Discord webhook in your server
   - Add as `discordWebhookApi` credential

8. **Telegram Bot**
   - Create bot via @BotFather
   - Get bot token
   - Add as `telegramApi` credential
   - Get chat ID for notifications

### 3. Update Configuration

1. Open the "Workflow Configuration" node
2. Update `notificationRecipient` with your email
3. Adjust `searchQuery` if needed
4. Modify `timeWindow` if desired

### 4. Update Notification Settings

1. **Gmail Node**: Update `sendTo` field with your email
2. **Discord Node**: Verify webhook URL is correct
3. **Telegram Node**: Update `chatId` with your chat/channel ID

### 5. Test the Workflow

1. Click "Execute Workflow" button
2. Monitor execution in n8n
3. Check for errors in the execution log
4. Verify notifications are received

### 6. Schedule the Workflow (Optional)

1. Add a "Schedule Trigger" node
2. Set it to run daily (e.g., 9:00 AM)
3. Connect it to "Workflow Configuration" node

## 📖 How to Use

### Manual Execution

1. Open the workflow in n8n
2. Click "Execute Workflow" button
3. Wait for execution to complete
4. Check your configured notification channels

### Scheduled Execution

1. Add a Schedule Trigger node
2. Configure schedule (e.g., daily at 9:00 AM)
3. Connect to workflow
4. Activate the workflow
5. The workflow will run automatically

### Monitoring Execution

- View execution history in n8n
- Check execution logs for errors
- Review data at each node
- Monitor notification delivery

## 🔍 Node Descriptions

### Workflow Configuration (Set Node)
Sets up workflow parameters that are used throughout the workflow. These can be referenced in other nodes using expressions.

### Search Nodes
- **Search X (Twitter)**: Queries Twitter API for tweets from verified accounts matching search criteria
- **Search Facebook**: Fetches posts from Facebook feed using Graph API
- **Search Reddit**: Searches Reddit for trending posts across all subreddits
- **Get a video** (YouTube): Searches YouTube for trending videos from the last 24 hours
- **Search** (Tavily): Searches news and web sources for breaking news and important events

### Merge Node
Combines outputs from all search nodes into a single array for processing.

### Format Signals for Analysis (Code Node)
This is a critical processing node that:
- Normalizes data from different platform APIs
- Extracts engagement metrics (likes, shares, comments, views)
- Calculates virality scores based on engagement
- Deduplicates content by URL and headline
- Sorts signals by importance
- Generates statistics and breakdowns
- Formats data for AI analysis

**Supported Platforms:**
- Twitter/X: Extracts likes, retweets, replies, views, verification status
- Facebook: Extracts reactions, comments, shares
- Reddit: Extracts upvotes, downvotes, comments, score
- YouTube: Extracts channel info, video metadata
- Tavily: Extracts relevance scores, source URLs
- RSS Feeds: Parses XML and extracts articles
- Hacker News: Extracts points and comments

### EVENT SYNTHESIZER (AI Agent)
Uses Google Gemini AI to:
- Analyze all collected signals
- Identify important events and trends
- Prioritize content by urgency and importance
- Create structured event summaries
- Generate human-readable notification body

**Output Structure:**
```json
{
  "events": [
    {
      "headline": "Event headline",
      "summary": "Event description",
      "urgency": "high|medium|low",
      "verificationStatus": "verified|unverified|false",
      "confidence": 0.0-1.0,
      "sourceSummary": "Platform and engagement info",
      "primarySourceUrl": "Direct link",
      "timestamp": "ISO-8601 timestamp"
    }
  ],
  "generatedAt": "ISO-8601 timestamp",
  "notificationBody": "Human-readable formatted digest"
}
```

### News Output Parser
Validates AI output against a strict JSON schema to ensure data quality and consistency.

### Google Gemini Model
AI language model that processes the formatted signals and generates the digest. Uses temperature 0.4 for balanced creativity and accuracy.

### Notification Nodes
- **Send Gmail Notification**: Sends formatted email digest
- **Send Discord Notification**: Sends markdown-formatted message to Discord channel
- **Send Telegram Notification**: Sends formatted message to Telegram chat/channel

### Error Handler
- **Error Handler Trigger**: Catches any errors in the workflow
- **Format Error Alert**: Formats error information
- **Backup Notification Handler**: Logs errors to console as backup

## 🛡️ Error Handling

The workflow includes comprehensive error handling:

1. **Error Handler Trigger**: Catches errors from any node
2. **Format Error Alert**: Creates structured error messages with:
   - Error timestamp
   - Workflow name
   - Execution ID
   - Error message
3. **Backup Notification Handler**: Logs errors to console for debugging

### Common Errors and Solutions

- **API Rate Limits**: Reduce search limits or add delays between requests
- **Authentication Errors**: Verify credentials are valid and not expired
- **Missing Data**: Check API responses and adjust search queries
- **Notification Failures**: Verify notification credentials and settings

## 🎨 Customization

### Modify Search Queries

Edit the search nodes to change what content is collected:
- Twitter: Modify the `searchText` parameter
- Reddit: Update the `keyword` parameter
- YouTube: Change the `q` filter
- Tavily: Adjust the `query` parameter

### Adjust AI Behavior

Edit the "EVENT SYNTHESIZER" node:
- Modify the system message to change AI behavior
- Adjust the prompt to focus on different content types
- Change temperature for more/less creative output

### Add More Notification Channels

1. Add new notification nodes (Slack, SMS, etc.)
2. Connect them to "EVENT SYNTHESIZER" output
3. Format messages using the `notificationBody` field

### Change Time Window

Update the `timeWindow` in "Workflow Configuration" or modify date filters in search nodes.

### Filter Content

Add filter nodes after "Format Signals for Analysis" to:
- Filter by minimum engagement
- Filter by platform
- Filter by verification status
- Filter by virality score

## 📊 Output Format

The workflow generates two types of output:

1. **Structured JSON**: Machine-readable event data with metadata
2. **Notification Body**: Human-readable formatted text for notifications

The notification body includes:
- Friendly greeting
- Events grouped by urgency (🔥 high, ⚡ medium, 💡 low)
- Brief summaries with key details
- Source information and timestamps
- Summary count

## 🔐 Security Notes

⚠️ **IMPORTANT**: Before using this workflow, you must replace all placeholder values in `bullet_app.json`:

- **Email addresses**: Replace `your-email@example.com` with your actual email
- **Credential IDs**: Replace all `YOUR_*_CREDENTIAL_ID` placeholders with your actual n8n credential IDs
- **Webhook IDs**: Replace all `YOUR_*_WEBHOOK_ID` placeholders with your actual webhook IDs
- **Telegram Chat ID**: Replace `YOUR_TELEGRAM_CHAT_ID` with your actual chat/channel ID
- **Workflow/Version IDs**: These will be auto-generated when you import the workflow

### Best Practices

- Store API credentials securely in n8n credentials (not in the workflow file)
- Use environment variables for sensitive data when possible
- Regularly rotate API keys and tokens
- Monitor API usage to prevent abuse
- Review notification recipients regularly
- Never commit actual credentials or API keys to version control

## 📝 License

This workflow is provided as-is for personal or commercial use.

## 🤝 Support

For issues or questions:
1. Check n8n execution logs
2. Verify all credentials are valid
3. Review API rate limits
4. Check notification channel settings

---

**Last Updated**: Based on workflow version `YOUR_VERSION_ID`
