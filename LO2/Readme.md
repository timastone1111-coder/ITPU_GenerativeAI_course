1. Zero-Shot (0 examples)
Classify this food delivery ticket. Categories: DELIVERY, PAYMENT, ORDER_ISSUE, ACCOUNT, OTHER. Priority: P1 (>60 min wait, billing, account), P2, P3. Ticket: "Pizza arrived without sauce and fries are cold. Order 48177."

Answer:
Category: ORDER_ISSUE
Priority: P3
Reasoning
•	Category (ORDER_ISSUE): Missing sauce and cold food reflect fulfillment/quality problems with the prepared order rather than a billing dispute (PAYMENT), login/profile issue (ACCOUNT), or logistics/tracking failure (DELIVERY).
•	Priority (P3): No wait time over 60 minutes, billing issue, or account lockout is mentioned, so it does not meet P1 criteria, and it is a standard partial/quality defect rather than an urgent escalation.
•	Order ID: 48177

2. One-Shot (1 example)
Classify the ticket in this exact format: CATEGORY | PRIORITY | ORDER_ID Example: Ticket: "Where is order 51002? Waiting 90 minutes." Answer: DELIVERY | P1 | 51002 Now classify: Ticket: "Pizza arrived without sauce and fries are cold. Order 48177."

Answer:
ORDER_QUALITY | P2 | 48177


3.  Few-Shot (3–5 examples)
Classify the ticket in this exact format: CATEGORY | PRIORITY | ORDER_ID If there is no order number, write "-". Ticket: "Where is order 51002? Waiting 90 minutes." Answer: DELIVERY | P1 | 51002 Ticket: "Someone hacked my account and changed my phone!" Answer: ACCOUNT | P1 | - Ticket: "Order 50877 had Sprite instead of Coke." Answer: ORDER_ISSUE | P2 | 50877 Now classify: Ticket: "Pizza arrived without sauce and fries are cold. Order 48177."

 Answer:
ORDER_ISSUE | P2 | 48177


4. Chain-of-Thought / CoT (Step-by-step thinking)
Rule: Priority is P1 if total waiting time is more than 60 minutes. First extract the numbers and add the total wait time. Then print the final line: CATEGORY | PRIORITY | ORDER_ID. Ticket: "Order 48280. Promised 45 minutes, already 20 minutes past that estimate."
 
 Answer:
•	Extracted numbers: 45 (promised wait time), 20 (additional elapsed time past estimate)
•	Total wait time: 45 + 20 = 65 minutes
•	Priority evaluation: 65 > 60 → P1
•	Category: Delivery / Delay
DELAY | P1 | 48280

5. ReAct / Agent 

You are a support agent with access to tools: get_order_status(order_id), get_courier_location(order_id). Check where order 48213 is and tell the customer why it is late.

Answer:
Your order #48213 is delayed by 65 minutes because the restaurant took longer to prepare your food.





