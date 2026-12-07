# Ex-4. Scenario-Based Report Development Utilizing Diverse Prompting Techniques

**Objective:** To design and develop an AI-powered chatbot that can handle customer inquiries, provide support, and improve customer experience in a retail environment. Prompts built with various AI prompting techniques are used to guide the experiment, data collection, analysis, and report creation.

---

## Aim

To design, prompt, and evaluate an AI-powered retail customer-support chatbot using diverse prompting techniques (zero-shot, few-shot, role-based, chain-of-thought, and structured-output prompting), and to produce a scenario-based report on its effectiveness in handling customer inquiries and improving customer experience.

---

## Algorithm

1. **Define the scenario** – Choose a retail setting (e.g., an online fashion and electronics store) and list the main customer needs: order tracking, returns/refunds, product information, payment issues, and complaints.
2. **Collect data** – Gather a set of sample customer queries, store policies (return window, shipping times, warranty), and a small product FAQ. Group queries by category and difficulty.
3. **Select prompting techniques** – Map each task to a technique:
   - Zero-shot → simple FAQs
   - Few-shot → consistent tone and response format
   - Role-based → brand voice and persona
   - Chain-of-thought → multi-step issues (refund eligibility)
   - Structured-output → ticket summaries and escalation
4. **Design the prompts** – Write a system prompt plus technique-specific prompts for each query category.
5. **Run the chatbot** – Feed the test queries to the AI model with each prompt style and record the responses.
6. **Evaluate** – Score every response on accuracy, relevance, tone/empathy, clarity, and resolution rate (scale 1–5).
7. **Analyse and compare** – Compare techniques and identify failure cases (hallucinated policies, vague answers, missed escalations).
8. **Refine prompts** – Improve weak prompts (add constraints, examples, fallback rules) and re-test.
9. **Generate the report** – Use a report-generation prompt to summarise findings, metrics, and recommendations.

---

## Prompt

### 1. System / Role-Based Prompt
```
You are "ShopBuddy", a friendly and professional customer-support assistant for
BrightCart, an online retail store. Answer only using the store policies provided.
If you are unsure or the issue is outside policy, politely offer to escalate to a
human agent. Keep replies under 80 words, be empathetic, and end by asking if there
is anything else you can help with.

Store policies:
- Returns accepted within 30 days with original packaging.
- Refunds are processed in 5–7 business days.
- Standard delivery: 3–5 business days; express: 1–2 business days.
- Electronics carry a 1-year warranty.
```

### 2. Zero-Shot Prompt (simple FAQ)
```
A customer asks: "What are your delivery times?"
Reply as ShopBuddy.
```

### 3. Few-Shot Prompt (consistent tone and format)
```
Reply to customer queries in the same style as the examples.

Customer: Where is my order #1021?
ShopBuddy: Sorry for the wait! Orders usually arrive in 3–5 business days. Please
share your order ID and email so I can check the status. Anything else I can help with?

Customer: Can I return a shirt I bought last week?
ShopBuddy: Yes! Returns are accepted within 30 days with original packaging. I can
start the return for you now. Anything else I can help with?

Customer: Do you sell gift cards?
ShopBuddy:
```

### 4. Chain-of-Thought Prompt (multi-step reasoning)
```
A customer bought headphones 40 days ago. They are defective and the customer wants
a refund. Think step by step: (1) check the return window, (2) check warranty
coverage, (3) decide the best resolution, then write a final reply to the customer.
```

### 5. Structured-Output Prompt (ticket summary and escalation)
```
Read the conversation below and return JSON with the fields:
issue_category, sentiment (positive/neutral/negative), resolved (true/false),
escalate_to_human (true/false), summary (max 25 words).
```

### 6. Data-Analysis Prompt
```
Here are 20 chatbot test results with scores for accuracy, tone, and resolution.
Calculate the average score per prompting technique, identify the weakest technique,
and suggest two improvements.
```

### 7. Report-Generation Prompt
```
Act as a business analyst. Using the results below, write a scenario-based report
with these sections: Introduction, Scenario, Methodology, Prompting Techniques Used,
Findings, Challenges, Recommendations, and Conclusion. Keep it professional and
under 600 words.
```

---

## Output

### Sample Chatbot Responses

| Technique | Customer Query | Chatbot Response |
|-----------|----------------|------------------|
| Zero-shot | What are your delivery times? | Standard delivery takes 3–5 business days and express takes 1–2 business days. Anything else I can help with? |
| Few-shot | Do you sell gift cards? | Great question! I don't have gift card details on hand, so I can connect you with a team member who can help. Anything else I can help with? |
| Chain-of-thought | Defective headphones, 40 days old, want refund | The 30-day return window has passed, but electronics have a 1-year warranty. Since the headphones are defective, you qualify for a warranty replacement or repair. I can start that claim now. Anything else I can help with? |
| Structured output | Angry customer, late order | `{"issue_category":"delivery delay","sentiment":"negative","resolved":false,"escalate_to_human":true,"summary":"Customer's order is late and they want urgent resolution."}` |

### Evaluation Summary (sample scores out of 5)

| Technique | Accuracy | Relevance | Tone | Clarity | Avg. |
|-----------|:--------:|:---------:|:----:|:-------:|:----:|
| Zero-shot | 4.0 | 4.2 | 3.5 | 4.0 | 3.9 |
| Few-shot | 4.4 | 4.5 | 4.6 | 4.5 | 4.5 |
| Role-based | 4.5 | 4.4 | 4.8 | 4.5 | 4.6 |
| Chain-of-thought | 4.7 | 4.6 | 4.3 | 4.4 | 4.5 |
| Structured output | 4.6 | 4.5 | 4.0 | 4.8 | 4.5 |

> Note: Scores above are illustrative sample values. Replace them with your own recorded results from the experiment.

### Sample Generated Report (excerpt)

> **Findings:** Role-based and few-shot prompting produced the most consistent brand voice and highest customer-satisfaction scores. Chain-of-thought prompting was most accurate for multi-step policy decisions. Structured-output prompts made ticket routing and escalation reliable. Zero-shot prompts worked for simple FAQs but sometimes lacked empathy.
>
> **Recommendation:** Combine a role-based system prompt with few-shot examples for everyday queries, and use chain-of-thought for refund and warranty cases.

---

## Result

The AI-powered retail chatbot was successfully designed and tested using diverse prompting techniques. The experiment showed that:

- **Role-based and few-shot prompts** improved tone, consistency, and brand alignment.
- **Chain-of-thought prompts** improved accuracy on multi-step issues such as refund and warranty eligibility.
- **Structured-output prompts** enabled automatic ticket summarisation and escalation.
- **Prompt refinement** (clear constraints, policy grounding, escalation rules) reduced hallucinated answers and improved resolution rates.

Thus, a well-designed combination of prompting techniques enables a chatbot to handle customer inquiries efficiently, provide reliable support, and enhance the overall customer experience in a retail environment.
