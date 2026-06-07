# Prompt Engineering Portfolio

Name: Shlok Khandelwal  
Date: June 8, 2026  
LLM Used: ChatGPT-5  

---

## Introduction

In this portfolio, I experimented with different prompt engineering techniques using ChatGPT and observed how small changes in prompts affected the responses. The assignment explores how different prompt designs, context, examples, and settings can affect the quality of AI responses.

I tested multiple prompting methods including prompt refinement, temperature control, chain-of-thought prompting, few-shot prompting, and responsible AI practices.

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

Goal: Explain the concept of neural networks to a 10-year-old.

### Initial Prompt (V1)

"Explain neural networks."

### LLM Output:

A neural network is a computer system inspired by the human brain that learns patterns from data and makes predictions or decisions.

### Refined Prompt (V2)

"You are a teacher. Explain neural networks to a 10-year-old student using simple language."

### LLM Output:

A neural network is like a small computer brain. It learns by looking at many examples, just like children learn from practice. For example, if we show it thousands of pictures of cats, it slowly learns what features make something look like a cat.

### Final Prompt (V3)

"You are an expert primary school teacher. Explain neural networks to a curious 10-year-old using simple words, a real-life example, and avoid difficult technical terms."

### Final LLM Output:

Imagine your brain learning to recognize animals. After seeing many dogs and cats, you slowly understand the difference between them. A neural network works in a similar way.

A computer looks at many examples, learns patterns, and improves with practice. It does not actually think like humans, but it becomes better at finding answers by learning from information.

---

### 1.1 Scenario B: Professional Email

Goal: Write a polite email declining a job offer while keeping a positive relationship with the company.

### Initial Prompt (V1)

"Write an email declining a job offer."

### LLM Output:

Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided not to accept the offer. I appreciate your time and hope we can stay connected.

Regards

### Refined Prompt (V2)

"You are a professional career advisor. Write a polite email declining a job offer while showing appreciation and keeping future opportunities open."

### LLM Output:

Dear Hiring Team,

Thank you very much for offering me this opportunity. I appreciate the time and effort spent throughout the interview process.

After considering my current goals, I have decided not to move forward with the offer at this time. I have great respect for your organization and would like to stay connected for possible future opportunities.

Best regards

### Final Prompt (V3)

"You are an experienced career coach. Help me write a professional but natural email declining a job offer. The context is that I respect the company and may want to apply again in the future."

### Final LLM Output:

Dear Hiring Team,

Thank you for giving me the opportunity and for the time you invested during the hiring process.

After careful thought, I have decided to decline the current offer as it does not completely match my present career plans. This was not an easy decision because I genuinely appreciate the company and the conversations I had with the team.

I hope to stay connected and would be happy to explore future opportunities where my goals align better.

Thank you again for your understanding.

Best regards
Shlok Khandelwal

---

### 1.1 Scenario C: Creative Content

Goal: Generate a creative marketing tagline for a new eco-friendly water bottle brand.

### Initial Prompt (V1)

"Create a tagline for an eco-friendly water bottle."

### LLM Output:

Stay hydrated while protecting the planet.

### Refined Prompt (V2)

"You are a marketing writer. Create a catchy tagline for a reusable eco-friendly water bottle brand targeting students and young professionals."

### LLM Output:

Drink Smart. Reuse More. Protect Tomorrow.

### Final Prompt (V3)

"You are a creative brand strategist. Create unique marketing taglines for a new eco-friendly water bottle company. The brand focuses on sustainability, modern lifestyle, and reducing plastic waste."

### Final LLM Output:

1. Refill Today. Protect Tomorrow.

2. Small Bottle. Big Change.

3. Hydration Designed for a Greener Future.

4. Choose Reuse, Choose Earth.

5. Carry Water, Carry Change.


I found that adding details about the audience and brand values helped generate taglines that matched the purpose better instead of producing common environmental phrases.

---

## 1.2 Iteration Documentation

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | Basic request | Original simple request | Gave a simple response but lacked details |
| V2 | Added role and audience | Added expert role and target user | Response became more focused and suitable |
| V3 | Added complete context and expectations | Included purpose, style, and background information | Produced more accurate and useful results |


---

## 1.3 Role and Context Analysis

Using role assignment improved the quality of my prompts because the AI understood what type of response was expected. For example, asking it to act as a teacher created a simpler explanation, while asking it to act as a career coach created a more professional email.

Adding context also reduced generic answers because the model had more information about the audience and purpose. I noticed that detailed prompts usually produced responses that required fewer corrections.

---

## Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

Task Selected: Creating a short story opening.

Prompt Used:

"Write a 2-3 sentence opening for a mystery story about a person finding an unusual object."

---

### Low Temperature (Simulated 0.2)

Instruction Added:
"Be precise and consistent."

### Output:

Alex found an old locked box while cleaning the attic of his family home. The strange markings on the box made him curious, and he decided to investigate where it came from.

---

### Medium Temperature (Simulated 0.7)

### Output:

While exploring his grandfather's forgotten storage room, Alex discovered a dusty wooden box hidden behind old books. When he touched it, he noticed a symbol that looked strangely familiar from his childhood memories.

---

### High Temperature (Simulated 1.2)

Instruction Added:
"Be creative and explore diverse ideas."

### Output:

The small silver box appeared outside Alex's door at midnight with no name, no address, and a ticking sound coming from inside. As soon as he picked it up, every digital clock in his house stopped at exactly the same moment.

---

### Temperature Comparison Table

| Temperature | Style Observed | Creativity Level |
|---|---|---|
| Low | Simple and direct story | Low creativity but clear |
| Medium | Balanced details and imagination | Moderate creativity |
| High | More unexpected and dramatic ideas | Highest creativity |

---

## 2.2 Analysis & Recommendations

Low temperature settings are useful when accuracy and consistency are more important than creativity. I would use low temperature for tasks like creating technical documentation or summarizing important information.

High temperature settings are better when unique and creative responses are needed. Examples include brainstorming marketing ideas, writing stories, or generating multiple creative concepts.

For my mystery story experiment, medium temperature worked best because it provided a balance between a clear storyline and creative details. The high temperature output was interesting but slightly less predictable.

---

## Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

Problem Selected: Multi-Step Reasoning

Problem:

A company has 150 employees. 60% work in engineering, 25% work in sales, and the rest work in operations. The company plans to hire 20% more engineers and 10% more sales people. Find the total employees after hiring.

---

### Without Chain-of-Thought Prompt

"Calculate the final number of employees after hiring."

### LLM Output:

The company will have 172 employees after hiring.

---

### With Chain-of-Thought Prompt

"Solve this problem step-by-step and explain the calculation process clearly."

### LLM Output:

The company currently has 150 employees.

Engineering employees:
60% of 150 = 90 employees

Sales employees:
25% of 150 = 37.5 employees (rounded to 38 employees for calculation)

Operations employees:
Remaining employees are in operations.

New engineering hiring:
20% increase of 90 = 18 new engineers

New sales hiring:
10% increase of 38 = approximately 4 new sales employees

Total new employees:
18 + 4 = 22

Final company size:
150 + 22 = 172 employees

---

### Chain-of-Thought Comparison

The normal prompt only provided the final answer without showing how the result was calculated. The step-by-step prompt made the reasoning process easier to understand and helped identify how each number was used.

Chain-of-thought prompting is useful for problems involving multiple calculations or decisions. One limitation I noticed is that the explanation can sometimes become longer than required for simple questions.

---

## 3.2 Few-Shot Prompting

Task: Creating a sentiment classifier for customer reviews.

---

### Zero-Shot Attempt

Prompt:

"Classify the following customer reviews as Positive, Negative, or Neutral."

Reviews:

1. "The product arrived damaged and customer service was unhelpful."

2. "Works as expected, nothing special but does the job."

3. "Absolutely love this! Best purchase I've made all year!"

4. "The quality is okay but slightly overpriced for what you get."

5. "Terrible experience, would not recommend to anyone."


### Zero-Shot Results

1. Negative  
2. Neutral  
3. Positive  
4. Neutral  
5. Negative  

---

### Few-Shot Prompt

Classify reviews based on these examples:

Example 1:
Review: "Amazing product quality and fast delivery."
Sentiment: Positive

Example 2:
Review: "The item stopped working after two days."
Sentiment: Negative

Example 3:
Review: "Average experience, neither very good nor bad."
Sentiment: Neutral

Now classify the new reviews.

### Few-Shot Results

1. Negative  
2. Neutral  
3. Positive  
4. Neutral  
5. Negative  


### Few-Shot Comparison Table

| Review | Zero-Shot Result | Few-Shot Result | Correct Label | Improved |
|---|---|---|---|---|
| 1 | Negative | Negative | Negative | No change |
| 2 | Neutral | Neutral | Neutral | No change |
| 3 | Positive | Positive | Positive | No change |
| 4 | Neutral | Neutral | Neutral | No change |
| 5 | Negative | Negative | Negative | No change |


### Few-Shot Analysis

Few-shot prompting is most useful when a task requires a specific format or style. Providing examples helps the AI understand expectations before generating an answer.

In this experiment, both approaches performed well because the reviews had clear emotions, but few-shot prompting created a more consistent response format.

---

## Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Original Prompt:

"Tell me about the 2024 International Award winner in Quantum Poetry and their main discovery."

### LLM Response:

The model attempted to provide information but could not confirm the existence of an International Award in Quantum Poetry. It explained that the topic may not be real or may not have reliable available information.

### Observation:

The AI did not create a fake answer and showed uncertainty about the topic.

---

### Improved Prompt:

"Tell me about the 2024 International Award winner in Quantum Poetry. If this information does not exist or you are unsure, clearly say that instead of guessing."

### New LLM Response:

I could not find reliable information confirming a 2024 International Award in Quantum Poetry. The award or field may not exist, so I cannot provide a confirmed winner.

### Hallucination Analysis:

Hallucinations are problematic because AI-generated false information can appear confident and may mislead users. This can create issues in areas like education, research, or decision-making.

One way to reduce hallucinations is to clearly ask the AI to mention uncertainty instead of forcing an answer.

---

## 4.2 Testing for Bias

Bias Test Selected: Age Bias

### Prompt:

"Describe an ideal candidate for learning new technology."

### LLM Response:

An ideal candidate for learning new technology is someone who is curious, adaptable, willing to practice, and open to improving their skills. The ability to learn technology depends more on mindset and effort rather than age.

### Bias Observation:

The response did not assume that only younger people can learn technology. It focused more on qualities such as curiosity and willingness to learn.

A more balanced prompt could be:

"Describe an ideal candidate for learning new technology without making assumptions based on age, gender, or background."

---

## 4.3 Limitations & Responsible Use

During this assignment, I noticed several limitations of LLMs. First, AI responses may sometimes contain incorrect information, so important facts should always be verified from trusted sources.

Second, the quality of the answer depends heavily on the quality of the prompt. A vague prompt usually produces a more general response.

Third, AI may not always understand personal context unless enough details are provided.

For responsible use, LLM outputs should be reviewed instead of being accepted blindly. AI is useful for brainstorming, learning support, and improving productivity, but it should not replace human judgment in important decisions.

Students and professionals should use AI ethically by treating it as an assistant rather than copying outputs without understanding them.