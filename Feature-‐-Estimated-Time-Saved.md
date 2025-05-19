> The latest Dwight-Powered time estimations can be found [here](https://github.com/kevinlogan94/ask-dwight/blob/c87d7cb3ad9f6a4cfbb498f6d0619489cd2a7dc9/utils/gamification.ts)

The time-saving feature will be the first gamification feature introduced into the Dwight App. The goal is to create awareness as to the value that Dwight offers and allow us to build a profile for the user so they can see all their personal insights.

## How time is estimated

The time is estimated by running a Regex pattern match on each prompt and inserting it into a category. Each category is given an estimated amount of time provided by the Dwight AI. This essentially means that the estimates are powered by Dwight, but his estimates are given up front to optimize performance. This gives each prompt its own time saved amount, which can then be summed up across conversations to give a total time saved.

### Multiple Category Match

Multi-Category Match Cap: 30 minutes

When we match multiple categories for one prompt, this tells us that the user is sending a strong request to Dwight. Dwight could respond to this by answering one at a time or not. Due to this, we will sum up the total amount of time saved across the categories, but cap it to keep the time realistic. 
 
### No Category Match

No-Category Match: 2 minutes

When we don't match any category, this usually means that the user is
- Making an unrelated remark or question.
- Answering a question from Dwight.
- Making a comment in regards to what Dwight has said.

These prompts will be given the lowest estimate.

### Categories

**1. Cold Email Drafting**
Writing a first-time email to someone you’ve never contacted before, usually to introduce a product or service.

**2. Follow-Up Email Drafting**
Writing a second or third email to someone you already messaged, nudging them to respond or re-engage.

**3. Email Sequence Creation**
Creating a series of emails that are sent over time as part of a campaign, each with a different message or angle.

**4. Message Drafting (LinkedIn, SMS, Slack, etc.)**
Writing short, direct messages for platforms like LinkedIn or text messaging—less formal than email, but still strategic.

**5. Lead List Generation**
Finding and listing potential customers based on specific criteria like industry, job title, or company size.

**6. Persona-Based Pitching**
Crafting messages tailored to a specific type of person (like a CFO or Marketing Director), based on their role and needs.

**7. Lead Scoring Logic / Frameworks**
Setting up rules to rate how good a potential customer is, so salespeople know who to focus on first.

**8. Call Script Creation**
Writing out what to say during a sales call, including an introduction, key points, and common responses.

**9. Objection Handling Templates**
Preparing smart replies to common pushbacks like “We don’t have budget” or “We’re not interested.”

**10. Competitor Battlecards / Differentiation**
Explaining how your product or service compares to others, and why it’s better, in a way that’s easy to use in sales conversations.

**11. CRM Note / Deal Summary Drafting**
Summarizing a customer conversation or deal status in a way that can be saved in a CRM system for later use.