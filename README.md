# Align Rehab Clinic: Cappy, a 24/7 AI Patient Front Desk

**Live client project** · Independent AI implementation work · Chiropractic clinic in Takoma Park, MD · n8n, OpenAI API, Railway, Jane App

![Cappy answering questions on the Align Rehab Clinic website (test conversation, not a real patient)](images/cappy-on-clinic-website.jpg)

*Test conversation, not a real patient. Three messages from the automated test suite (Dec 4, 2026), shown together. The site in the background is alignrehabclinic.com.*

---

## The problem

Align Rehab is a small practice. The owner, Dr. Ari, treats patients all day, and he was also the one answering every "How much is a visit?" and "Do you take my insurance?" message on his cell. Questions that came in after hours went to voicemail, and some people simply booked somewhere else.

He didn't need a fancy chatbot. He needed the routine questions handled well, the clinical ones left to him, and nothing that could put a patient at risk.

## What I built

Cappy is the clinic's bilingual website assistant. It answers hours, services and pricing questions 24/7, in English or Spanish, using only the clinic's own FAQ, and gets patients booked in Jane App. The owner no longer fields routine questions on his cell.

Every message goes through the same steps:

1. **Check for emergencies first.** A keyword screen looks for red flags like chest pain, numbness or loss of bladder control. If it finds one, Cappy sends a fixed reply telling the person to call 911. The AI never writes that answer.
2. **Classify the message.** The model sorts it into a type, such as pricing and hours, a general "can you help with my back pain?" question, scheduling, billing, or a clinical question.
3. **Route it.**
   - Routine questions get a short answer written only from the clinic's FAQ. If the FAQ doesn't cover it, Cappy doesn't guess.
   - Clinical and billing questions are handed to Dr. Ari ("he can answer this personally at your visit").
   - Scheduling requests go straight to the booking link.
4. **Log it** to a Google Sheet so the clinic can see what kinds of questions come in and which ones need follow-up. The log records the type of question and how it was handled, never the patient's own words.

![Phone view of a test conversation, with the route each message took](images/cappy-test-chat.jpg)

## Earning the owner's trust before launch

A clinic can't afford a bot that makes things up. Before go-live I built an automated test runner that fires a list of tricky messages at the agent (emergencies, pregnancy questions, services the clinic doesn't offer, prices that aren't listed) and checks what comes back. The agent passed **30 of 30** of those edge-case tests before the owner signed off. Emergencies get a fixed 911 reply, and no patient text is kept in the logs, so the owner could trust it with private data.

## Results (measured over 30 days)

- **46.5% of conversations came in outside office hours.** Those used to go to voicemail. Now they get an instant answer.
- **16.2% of people clicked through to book** in Jane App.
- Routine pricing and FAQ questions no longer land on the owner, and clinical questions still go to him, not the bot.

## Beyond the bot

The engagement wasn't only the assistant. Working with the owner, I also:

- **Reworked the new-patient offer**, which raised the package take rate from **12.1% to 18.5%**.
- **Launched a free progress-check win-back program** for lapsed patients, which brought back **8.3%** of the patients contacted.

## What's in this repo

| Folder | What it is |
| --- | --- |
| `workflows/cappy-inquiry-agent.json` | The main n8n workflow: emergency screen, classifier, routing, FAQ answers, logging |
| `workflows/cappy-website-chat.json` | The chat window on the website that sends messages to the agent |
| `workflows/cappy-test-runner.json` | The test runner used for the 30 edge-case tests |
| `docs/clinic-faq-en-es.pdf` | The English and Spanish FAQ the agent answers from (public clinic information) |
| `images/` | Screenshots of test conversations |

The workflow files are exports with credentials, sheet IDs and server addresses removed. To try them, import them into n8n and connect your own OpenAI and Google Sheets accounts.

## Privacy

No real patient conversations are in this repo. Every chat shown is a labeled test message. The results above are percentages only, and no patient names or messages are shared.

## Tools

n8n · OpenAI API (GPT-4.1 mini) · Railway · Google Sheets · Jane App (booking)

---

Built by [Jon Wright](https://www.linkedin.com/in/jon--wright), independent AI Implementation Consultant.
