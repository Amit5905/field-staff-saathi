# Field Staff Saathi

**A Hindi / English / Hinglish policy assistant for microfinance field staff.**
Loan officers ask a question about loan eligibility, KYC, group training, collection rules or grievances, by typing or speaking, and get a short answer taken only from the company's policy documents, with the document name and page number for every fact. When the policy is unclear or says to escalate, Saathi tells the officer to confirm with the Branch Manager instead of guessing.

Built for **Homingo Hack Days Ed. 01** (LLM apps track) by Amit Sharma.

Live demo: https://amit5905.github.io/field-staff-saathi/

---

## The problem

Microfinance field officers work in villages, far from the branch. They meet customers every day and face questions like:

- "Aadhaar and Voter ID have a different spelling of the name. Can I still process the loan?"
- "This member already has loans from 3 lenders. Is she eligible?"
- "Can I go to the borrower's house for collection at 7 PM?"

The answers are in long policy PDFs, usually in English, that nobody opens in the field. Officers call their Branch Manager or guess. Wrong guesses lead to rejected files, compliance breaches (RBI fair-practice rules) and unhappy customers. New joiners are hit the hardest.

## What it does

- **Answers only from policy documents.** A sample JLG field policy is preloaded; you can attach your own policy PDFs.
- **Cites the source** for every answer: document name, page number and a short quote.
- **Speaks the officer's language:** Hindi (Devanagari), Hinglish, or English, or automatically the language of the question.
- **Voice in and out:** tap the mic to ask in Hindi or English; tap "Sunao" to hear the answer (Chrome).
- **Safe escalation:** if the answer is not in the documents, or the policy says to escalate, it shows "Branch Manager se confirm karein".
- **No server, no stored data:** a single static web page. The API key stays in the user's browser.

## How to run

### Option 1: live link
1. Open https://amit5905.github.io/field-staff-saathi/ in Chrome.
2. Get a free Gemini API key from https://aistudio.google.com/apikey.
3. Paste the key in **Setup** and press **Save key** (saved only in your browser's localStorage).
4. Tap a sample question, or type / speak your own.
5. Optional: attach your own policy PDF under **Policy documents**.

### Option 2: run locally
```bash
git clone https://github.com/Amit5905/field-staff-saathi.git
cd field-staff-saathi
python3 -m http.server 8000
# open http://localhost:8000 in Chrome
```
No build step and no dependencies.

## How it works

```
Officer (text or voice, Hindi/English)
        │  Web Speech API (hi-IN) for voice input
        ▼
index.html (browser)
  • builds a grounded prompt: rules + sample policy pages + question
  • attaches uploaded policy PDFs as inline data
        │  HTTPS, API key in x-goog-api-key header
        ▼
Google Gemini API (generateContent, gemini-2.5-flash, JSON output)
        │  {answer, sources[{document, page, quote}], escalate}
        ▼
Answer card with page citations + escalation flag + text-to-speech
```

The prompt tells the model to answer only from the provided documents, cite every fact, never invent numbers, reply in the chosen language, and return structured JSON. Temperature is 0.2 for consistent answers.

## AI tools, models and libraries used

| What | Used for |
| --- | --- |
| Google Gemini API, model `gemini-2.5-flash` (changeable in the UI) | Reading the policy text and PDFs, answering with citations, JSON output |
| Gemini native PDF understanding (`inline_data`, `application/pdf`) | Using the company's own policy PDFs without a separate parser |
| Web Speech API (SpeechRecognition, SpeechSynthesis) | Hindi / English voice input and spoken answers |
| HTML, CSS, vanilla JavaScript | The whole app, no frameworks |
| Hark (AI assistant) | Helped write the code, the sample policy and this README |

## Files

| File | What it is |
| --- | --- |
| `index.html` | The full app (UI, prompt, Gemini call, voice) |
| `sample-policy.js` | A 5-page sample JLG field policy for the demo |
| `DEMO_SCRIPT.md` | The 2-minute demo video script |

## Note on the sample policy

The preloaded policy is **fictional training content written for this demo**, based on common microfinance practice and RBI microfinance guidelines (household income cap of Rs 3 lakh, 50% repayment-to-income cap, fair-practice rules). It is not any company's real policy. For real use, attach your organisation's approved policy PDFs.

## Security and privacy

- No API key is stored in this repository or in the code. Each user enters their own key; it is kept in their browser only.
- Uploaded PDFs are sent only to the Gemini API for that question and are not stored anywhere by the app.
- Do not upload documents containing customer personal data.

## What's next

- A small backend proxy (Cloud Run) so field staff don't need their own key.
- Offline FAQ cache for low-network villages.
- Gemini Live for full voice conversations and role-play practice for new joiners.
- Trainer dashboard showing the most-asked questions, to find training gaps.

## License

MIT
