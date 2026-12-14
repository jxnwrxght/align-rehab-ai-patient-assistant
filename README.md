# Align Rehab Clinic: Cappy, a 24/7 AI Patient Assistant

**Live client project** · Chiropractic and rehab clinic in Takoma Park, MD · Built with n8n and the OpenAI API, hosted on Railway

![Cappy answering questions on the Align Rehab Clinic website (test conversation, not a real patient)](images/cappy-on-clinic-website.jpg)

*Test conversation, not a real patient. Three messages from the automated test suite (Dec 4, 2026), shown together. The site in the background is alignrehabclinic.com.*

---

## The problem

Align Rehab is a small practice. The owner, Dr. Ari, treats patients all day, and he was also the one answering every "How much is a visit?" and "Do you take my insurance?" message. Questions that came in after hours or mid-session waited, and some people simply booked somewhere else.

He didn't need a fancy chatbot. He needed the routine questions handled well, the clinical ones left to him, and nothing that could put a patient at risk.

## What I built

Cappy is the clinic's website assistant. It answers patient inquiries 24/7, in English or Spanish, using only the clinic's own FAQ and pricing, and then points people to online booking in Jane App. That way the owner no longer fields routine pricing and booking questions on his personal cell between patients.

Every message goes through the same steps:

1. **Check for emergencies first.** A keyword screen looks for red flags like chest pain, numbness or loss of bladder control. If it finds one, Cappy sends a fixed reply telling the person to call 911. The AI never writes that answer.
2. **Classify the message.** The model sorts it into a type, such as pricing and hours, a general "can you help with my back pain?" question, scheduling, billing, or a clinical question.
3. **Route it.**
   - Routine questions get a short answer written only from the clinic's FAQ. If the FAQ doesn't cover it, Cappy doesn't guess.
   - Clinical and billing questions are handed to Dr. Ari ("he can answer this personally at your visit").
   - Scheduling requests go straight to the booking link.
4. **Log it** to a Google Sheet so the clinic can see what kinds of questions come in and which ones need follow-up.

![Phone view of a test conversation, with the route each message took](images/cappy-test-chat.jpg)

## Earning the owner's trust before launch

A clinic can't afford a bot that makes things up. Before go-live I built an automated test runner that fires a list of tricky messages at the agent (emergencies, pregnancy questions, services the clinic doesn't offer, prices that aren't listed) and checks what comes back. The agent passed **30 of 30** of those edge-case tests before the owner signed off.

## Judgment calls

Some of the most important decisions were about what not to automate.

- **Kept the bot off his text messages.** Most current patients reach Dr. Ari by text on his cell. An AI could have answered those too, but he texts his patients himself, and that personal touch is part of why they keep coming back. Cappy covers the website, where new visitors don't have his number yet, and the texting stays his.
- **No promises nobody will keep.** No one at the clinic watches a dashboard, so Cappy never says "we'll get back to you." Every reply answers what it can and ends with the booking link.
- **Plain rules over AI confidence.** In testing, the AI once rated numbness and tingling after a car accident as "not urgent," and another time reported 95% confidence on a message it never actually received. So emergencies and suspicious messages are caught by fixed keyword rules, and those rules always win over the AI's own judgment.
- **Don't keep what patients write.** The log is meant to show what kinds of questions come in, not to store health details. So the log records the type of question, how it was handled and the time, never the patient's message, name or contact details.
- **Don't trust a passing score blindly.** One test run crashed and the sheet quietly kept the old results, which looked like a pass. Now any test that doesn't run shows as MISSING instead.

## Results

- Patient questions are answered instantly, day or night, instead of waiting for a gap between appointments.
- Routine pricing and FAQ questions no longer land on the owner.
- Emergencies always get the same safe 911 reply.
- Clinical questions still go to the doctor, not the bot.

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

No real patient conversations are in this repo. Every chat shown is a labeled test message. No patient count or usage figures are stated because I don't have a reliable number to share.

## Tools

n8n · OpenAI API (GPT-4.1 mini) · Railway · Google Sheets · Jane App (booking)

---

Built by [Jon Wright](https://www.linkedin.com/in/jon--wright), AI Implementation Consultant.
