# Provider Settings

Configure subtitle providers, translation services, anti-captcha services, and metadata sources.

## Subtitles Tab

**Enabled Providers**

Select which subtitle providers Bazarr should use when searching for subtitles.

!!! tip
    **Best Practices**

    - Enable multiple providers for better coverage
    - Create accounts with providers for faster/better results
    - Some providers require paid anti-captcha services
    - Support free providers when possible

<!-- -->
!!! note
    **Provider Types**

    - **Freemium**: Free tier available, optional premium
    - **Paid**: Requires subscription or credits
    - **Free**: Completely free
    - **Special**: Unique providers like embedded subtitle extractors

---

## Translation Tab

Automatic subtitle translation using AI services.

**Score for Translated Episode and Movie Subtitles**

Quality score assigned to translated subtitles automatically.

**Translator Service**

Choose which translation service to use:

- **None**: Disable translation (default)
- **Google Translate**: Free, good quality
- **Gemini**: Google's advanced AI model
- **Lingarr**: Self-hosted translation service
- **OpenAI-compatible API**: Any server that implements the OpenAI API, such as a local Ollama or LM Studio instance

### Google Translate

No additional configuration needed. Uses free Google Translate API.

### Gemini Configuration

**Gemini Model**

Specify which Gemini model to use for translation.

**Gemini Batch Size**

Number of subtitle lines sent per API request.

- **Default**: 300 lines
- **Higher values**: Fewer API calls, faster but risk timeouts
- **Lower values**: More API calls, slower but more reliable

!!! tip
    Start with 300, adjust based on success/timeout rates.

**Gemini API Keys**

Add API keys generated from https://aistudio.google.com/apikey

!!! note
    Bazarr rotates across multiple keys for rate limiting.

**Add Translation Info at Beginning**

Include metadata about the translation at the start of subtitle file.

### Lingarr Configuration

Self-hosted subtitle translation service.

**Lingarr Endpoint**

Base URL of your Lingarr instance (e.g., `http://localhost:9876`)

**Lingarr API Key** (optional)

API key for authentication if your Lingarr requires it.

**Request Timeout (seconds)**

Maximum time Bazarr waits for Lingarr to translate a whole subtitle file. Increase it for slow models.

- **Default**: 1920 (32 minutes)

### OpenAI-Compatible API Configuration

**OpenAI-Compatible API Base URL**

The OpenAI API root of your server, for example `http://127.0.0.1:11434/v1`. A bare host is also treated as the `/v1` API root.

**Model**

Name of the model to use on that server.

**API Key** (optional)

API key for authentication if your server requires one.

**Batch Size**

Number of subtitle lines sent per request. Minimum 1.

**Request Timeout (seconds)**

Maximum time Bazarr waits for a request to complete. Minimum 1.

**Test Connection**

Sends one English-to-French translation using the current values. The button is available once the base URL and model are set. The test does not save the values.

### Translation Fallback

**When the requested language is unavailable, download and translate a fallback subtitle**

When enabled, Bazarr downloads a subtitle in a fallback language and translates it with the selected translator. The result is saved as a separate target-language subtitle.

**Fallback Source Language (ISO 639-1)**

Language of the subtitle to translate from.

- **Default**: `en`

---

## Protection Tab

Anti-captcha services for providers that require them.

### Anti-Captcha Options

Some subtitle providers require solving CAPTCHAs. Configure an anti-captcha service to solve them automatically.

**Anti-Captcha Provider**

Choose your anti-captcha service:

- **Anti-Captcha.com**: Recommended, affordable free tier
- **Death by Captcha**: Alternative service
- **CaptchaAI.com**: Another alternative

#### Anti-Captcha.com Configuration

**Account Key**

Your Anti-Captcha account key (API key)

!!! tip
    Register at [Anti-Captcha.com](http://getcaptchasolution.com/eixxo1rsnw)

#### Death by Captcha Configuration

**Username**

Your Death by Captcha account username

**Password**

Your Death by Captcha account password

Website: https://www.deathbycaptcha.com

#### CaptchaAI.com Configuration

**Account Key**

Your CaptchaAI account key (API key)

Website: https://captchaai.com

---

## Metadata Tab

**Metadata Providers**

Enable metadata providers for enhanced subtitle information and provider integration.

Examples include:

- IMDb integration for movie/series info
- TheMovieDB for extended metadata
- Other metadata enrichment services

---

## Advanced Tab

**Disable All Providers HTTPS Certificate Validation**

Disable SSL/TLS certificate verification for all provider connections.

!!! caution
    Security risk! Only use if you understand the implications and have SSL issues with providers.

<!-- -->
!!! warning
    **When to Use**

    - Provider has self-signed certificate
    - Corporate proxy intercepting SSL
    - Testing/development environment

<!-- -->
!!! caution
    Do NOT use in production unless absolutely necessary.
