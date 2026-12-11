# Azure AI Content Safety Demos

A collection of small, runnable Python scripts demonstrating **Azure AI Content Safety** and the related Azure AI services that replace the retired **Azure Content Moderator**:

- **Text moderation** — detect hate, sexual, self-harm, and violence content with severity scores.
- **PII detection & redaction** — find personally identifiable information (emails, phone numbers, addresses, bank details) and produce a redacted version of the text.
- **Image moderation + OCR + people detection** — score images for harmful content, extract text from them, and detect people.
- **Custom blocklists** — filter text against your own list of terms (competitor names, confidential terms, domain-specific profanity), including wildcard matching.

Each script is standalone: run it and it prints a report to the terminal.

## Prerequisites

- Python 3.10+ (dependencies verified on Python 3.14)
- An Azure subscription
- The following Azure AI resources (a single multi-service Cognitive Services resource can cover all three):
  - **Content Safety** — text/image moderation and blocklists
  - **Language** — PII detection (used by `TextAnalysisContentSafetyPII.py`)
  - **Computer Vision** — OCR and people detection (used by `ImageAnalysis.py`)

## Setup

```bash
# 1. Create and activate a virtual environment (.venv already exists in this folder)
python3 -m venv .venv
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure credentials
cp .env.example .env
# then edit .env and fill in your endpoint(s) and key(s)
```

### Environment variables

| Variable | Used by | Purpose |
| --- | --- | --- |
| `AZURE_CONTENT_SAFETY_ENDPOINT` | all scripts | Content Safety endpoint |
| `AZURE_CONTENT_SAFETY_KEY` | all scripts | Content Safety key |
| `AZURE_LANGUAGE_ENDPOINT` | `TextAnalysisContentSafetyPII.py` | Language service endpoint (PII detection) |
| `AZURE_LANGUAGE_KEY` | `TextAnalysisContentSafetyPII.py` | Language service key |
| `AZURE_COMPUTER_VISION_ENDPOINT` | `ImageAnalysis.py` | Computer Vision endpoint (OCR, people detection) |
| `AZURE_COMPUTER_VISION_KEY` | `ImageAnalysis.py` | Computer Vision key |

## Project files

### `TextAnalysisContentSafety.py`
**Quick-start text moderation demo.** Analyzes a short hardcoded sentence against the four Content Safety categories (hate, sexual, self-harm, violence) and prints the severity of each. A minimal "hello world" for the Content Safety SDK.

### `TextAnalysisContentSafetyProfanity.py`
**Full text moderation report for a file.** Reads `sample.txt`, runs the same four-category analysis, prints a per-category severity score, gives an overall pass/warn assessment listing flagged categories, and dumps the raw response for inspection.

> Note: both text scripts request `output_type="FourSeverityLevels"`, so severities come back on the reduced **0 / 2 / 4 / 6** scale — not every integer from 0 to 6. The inline comment in the code that says "Returns severity 0-6" is misleading.

### `TextAnalysisContentSafetyPII.py`
**Moderation + PII detection combined.** Reads `sample.txt` and produces a three-part report:
1. Harmful-content detection (Content Safety).
2. PII detection (Azure AI Language) — entities grouped by category with confidence scores, plus a **redacted version** of the text with PII removed.
3. A summary with publish/review recommendations (flags high-severity content and sensitive PII such as emails, phone numbers, addresses, IPs, and bank details).

### `ImageAnalysis.py`
**Image moderation, OCR, and people detection.** For each image URL in its `IMAGE_LIST`:
1. Downloads the image and sends it to Content Safety for hate/self-harm/sexual/violence scoring.
2. Runs OCR (Read API) via Computer Vision to extract any text in the image.
3. Runs people detection, reporting confidence scores and bounding boxes.
4. Prints a per-image summary (safe/flagged, text found, people found).

Edit `IMAGE_LIST` at the top of the file to test your own images.

### `BlockList.py`
**Custom blocklist lifecycle demo** (interactive — pauses for Enter at the start and asks before cleanup). Walks through 10 steps:
1. Create a blocklist (`DemoBlocklist`)
2. Add blocked terms (with `*` wildcards, e.g. `k*ll`)
3. Wait for propagation
4. Analyze test texts against the blocklist
5–8. List/get blocklists and individual items
9. Remove an item
10. Delete the blocklist (optional cleanup)

> Blocklist changes take ~5 minutes to propagate across the service in production; the demo waits only 10 seconds, so early matches may not appear immediately.

### `sample.txt`
Sample input for the text scripts — a support-ticket-style email deliberately containing PII (employee ID, emails, phone number, address, IP, bank details) and harmful content (threats, self-harm, hate), so the moderation and redaction output has something to find.

### `requirements.txt` / `.env.example`
Python dependencies and the credential template described above.

## Running the scripts

```bash
source .venv/bin/activate

python TextAnalysisContentSafety.py            # quick text moderation
python TextAnalysisContentSafetyProfanity.py   # text moderation report on sample.txt
python TextAnalysisContentSafetyPII.py         # moderation + PII redaction report
python ImageAnalysis.py                        # image moderation + OCR + people detection
python BlockList.py                            # interactive blocklist demo
```

> `BlockList.py` creates a real blocklist (`DemoBlocklist`) in your Azure resource — accept the cleanup prompt at the end, or delete it manually from the portal, to avoid leaving stray resources behind.

## References

- [Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/)
- [PII detection (Azure AI Language)](https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/)
- [Content Safety blocklists](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/how-to/use-blocklist)
- [Azure AI Vision Image Analysis](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis)
