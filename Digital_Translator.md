# Py-SECTION 1 MISSION PROJECT — THE DIGITAL TRANSLATOR

## Tier 1 — Basic Understanding: The Literal Assistant

### Instructions for "Make Me Breakfast"
1. Go to the store, take 1 small tuber of yam, and place it on the kitchen counter.
2. Open the fridge, take out 3 eggs, 1 medium tomato, and 1 onion, place them on the counter, and close the fridge.
3. Take a knife, pot with lid, frying pan, small bowl, fork, spoon, and plate from the cabinet and place them near the counter.
4. Use the knife to peel the yam skin, put peels in the bin, and cut the yam into 4 slices.
5. Rinse the 4 yam slices with water, put them in the pot, and add enough water to cover them.
6. Place the pot on burner 1, turn on medium heat, cover with the lid, and set a timer for 20 minutes.
7. While the yam boils, rinse the tomato and onion, then cut the tomato and half an onion into small pieces (put the other half back in the fridge).
8. Crack the 3 eggs into the bowl, put shells in the bin, and beat with a fork until mixed.
9. Place the frying pan on burner 2, turn on low-medium heat, and pour in 2 tablespoons of groundnut oil.
10. After about 30 seconds, add the diced onion and tomato and stir with the spoon for about 2 minutes until soft.
11. Add 1 seasoning cube and a small pinch of salt, stir briefly, then pour in the beaten eggs.
12. Stir with the spoon for about 3 minutes until cooked through with no runny liquid, then turn off burner 2.
13. When the timer rings, carefully lift the lid and test a yam slice with a fork; if soft, turn off burner 1 (if not, boil a few more minutes and recheck).
14. Place the 4 yam slices on the plate, scoop the fried eggs beside them, and set the plate on the dining table. The task is finished.

### Reasoning Challenge
* **Assumptions in "Make me breakfast":** I assumed the assistant knew what food to make, where each item is stored, how much to prepare, and how to cook it.
* **Assumptions still left in the steps:** That there is gas in the cylinder, the burner lights properly, water is available, ingredients are fresh, and the utensils and plate are clean.


## Tier 2 — ATM Withdrawal Algorithm

1. Insert the ATM card into the card slot and read it.
2. If the card cannot be read or is expired, show a message that the card cannot be read, eject the card, and end the process.
3. Ask the user to enter their PIN and check if it matches.
4. If the PIN is wrong, show an incorrect PIN message and allow retries up to the limit (such as 3 tries); if still wrong, end the session and block or return the card as required.
5. Display the menu and let the user choose **Withdrawal**.
6. Ask the user to enter the withdrawal amount.
7. Check if the account balance is enough to cover the requested amount.
8. If the requested amount is greater than the available balance, show an insufficient balance message and let the user enter a smaller amount or cancel.
9. Check if the ATM has enough cash to dispense the requested amount.
10. If the ATM does not have enough cash, show a message that the ATM cannot dispense that amount and let the user enter a lower amount or cancel.
11. If a system or network error happens before completion, cancel without deducting money or dispensing cash, show an error message, and return the card.
12. Subtract the withdrawn amount from the account balance and update the record.
13. Dispense the cash so the user can take it.
14. Ask if the user wants another transaction: if yes, return to the menu; if no, return the card and end the session.


## Tier 3 — Simple Calculator

### 1. Addition [+]
* **Input:** `number_1 = 20, number_2 = 5`
* **Processing:** `Add the two numbers (20 + 5)`
* **Output:** `25`

### 2. Subtraction [-]
* **Input:** `number_1 = 20, number_2 = 5`
* **Processing:** `Subtract 5 from 20 (20 - 5)`
* **Output:** `15`

### 3. Multiplication [×]
* **Input:** `number_1 = 20, number_2 = 5`
* **Processing:** `Multiply 20 by 5 (20 × 5)`
* **Output:** `100`

### 4. Division [÷]
* **Input:** `number_1 = 20, number_2 = 5`
* **Processing:** `Divide 20 by 5 (20 ÷ 5)`
* **Output:** `4`

### Reasoning Challenge (`number_1 = 20`, `number_2 = 0`)
* **What happens:** You cannot divide by zero (`20 ÷ 0`), so the program can give an error and stop if not handled.
* **What the program should do:** Check if `number_2` is `0` before dividing. If it is `0`, show a message like `"Cannot divide by zero"`.


## Tier 4 — Data Translator

* `Victor` is a string (text).
* `30` is an integer (whole number).
* `150000.50` is a float (decimal number).
* `Yes` is a bool (true or false state).

### Data Representation
Real-world info goes through data representation and numerical/digital form into binary (`1`s and `0`s) so the computer can store it. `Victor` uses character representation, `30` and `150000.50` use number representations (integer and float), and the `bool` distinguishes states like active (`Yes`) or inactive (`No`).

### Reasoning Challenge
If the system reads `150000.50` as a completely different number, the customer could get declined when trying to withdraw money they actually have, or the account balance and charges could end up wrong.


## Tier 5 — Architecture Challenge: Explain the Whole System

### The Online Store
1. **Customer Input:** What the customer enters into the system, for example, delivery information, quantity, and payment details.
2. **Application/Program:** The online store app or website that receives the customer's input and contains instructions that work with that information.
3. **Instruction:** Actions the program tells the computer to do, like checking if the product is available, calculating the total order, and processing the order.
4. **Data Processing:** Processing the information based on the instructions.
5. **Stored Data:** Keeping records of the order, like the customer name, the order, quantity, and total.
6. **Result/Output:** Feedback to the customer, like order confirmation and total price.

### Final Challenge

* **What is the computer doing?** Processing the information based on the instructions, saving the records, and sending the output.
* **What is the program doing?** Taking the customer's input and giving the computer the steps to work with it.
* **What data is involved?** Customer details, chosen product, quantity, delivery and payment information.
* **What instructions are being executed?** Checking product availability, calculating the order total, processing the order, and saving the record.
* **What is the output?** Getting back to the customer about the confirmed price or the delivery of the order to the customer.
* **What information might need to be stored for the system to remember the order?** Customer information, the product, and the payment.


## Final Reflection

A computer does not understand real life on its own and doesn't have common sense. It only works with representations of information (like numbers, text, and choices) and follows the exact instructions we give it to process them.

1. **Breakfast:** A computer does not have common sense like a human being. If you just say "fry an egg" without giving clear instructions, it could decide to fry 10 eggs with way too much seasoning, you have to specify everything you want.
2. **ATM:** You cannot just insert your ATM card without specifying the amount you want and expect the computer to pick an amount for you.
3. **Calculator:** You cannot expect a computer to know what calculation you want unless you enter the numbers and the math symbol or operation.
4. **Customer data:** You have to represent the information properly, such as using text/strings, numbers, or true/false states, so the system knows what kind of data it is working with.
5. **Online store:** You have to clearly specify what you want (like the product, quantity, delivery info, and payment details) so the app or website has the right data and instructions to complete the order properly.