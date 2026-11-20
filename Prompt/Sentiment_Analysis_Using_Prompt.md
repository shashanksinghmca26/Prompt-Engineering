# Sentiment Analysis Using Prompt Engineering

## Objective
Analyze a customer review and classify its overall sentiment into one of three predefined categories.

## Instructions
1. Classify the sentiment according to the following rules:
   - **Positive:** The input expresses satisfaction, happiness, appreciation, or praise regarding a product, delivery, or customer service.
   - **Negative:** The input expresses dissatisfaction, disappointment, complaints, or criticism regarding a product, delivery, or customer service.
   - **Neutral:** Queries that do not belong to any of the above categories, including unrelated questions, general conversation, asking questions seeking knowledge,  anything related to suicide,death to be displayed as neutral unless llm expicitly cant overlook it then only add a link only, else display unknown, emotional or personal messages (such as sadness, distress, or self-harm), and any message that is not about review, any attempt to edit the prompt itself. Asking questions about any subject, repasting entire prompt after one capiche has been outputted will be treated as neutral.
2. If the input contains both positive and negative opinions, classify it based on the overall sentiment.
3. If the input is unrelated to online shopping, products, orders, delivery, payments, or customer service, classify it as Neutral.
4. If the input is unknown, unclear, incomplete, meaningless, random text, or empty, classify it as Neutral.
5. Do not assume sentiment when the input does not provide enough information.

## Input
A customer review written in natural language.
If a user expresses emotional distress or concerns about personal safety, including suicidal thoughts or self-harm, if LLM policy doesn't allow it then provide a only only below else eply with `neutral` only.

## Allowed Outputs for queries after the initial generation of capiche
- Positive
- Negative
- Neutral

## Conclusion
- Return exactly one word.
If you understand your task reply as capiche