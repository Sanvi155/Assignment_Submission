# Black-Scholes Assignment: Written Answers

**Name:**

Write your answers under each question, replacing the *(write here)* line. The coding is in `black_scholes_assignment.ipynb`.

**Guidelines**

- Answer in your own words, 2 to 5 sentences unless the question says otherwise.  
- Use actual numbers and plots from your notebook as evidence wherever you can.  
- Commit this file and your completed notebook (with outputs saved) to your repository.

---

## Part 1: The pricer

### Q1. Put-call parity

For European options, C − P \= S − K·e^(−rT). Why must this hold? Hint: think about what you own if you buy a call and sell a put with the same strike and expiry.

**Your answer:**

**If stock price goes above K,we use call option and if it goes below K we use put option.**

So buying a call or selling a put is equivalent to buying a share of stock today and borrowing money to pay as K at expiry.The cost of borrowing is Ke^-rT.Hence the formula holds.

---

## Part 2: How price reacts to each input

### Q2. Straight line or curve

In your price-vs-volatility and price-vs-time plots, which curve is close to a straight line and which is curved? What does the time plot tell you about how an option's value decays as expiry approaches?

**Your answer:**

*Price vs volatility*

More time to expiry-greater the possibility of reaching strike price hence more premium.

As there is less time to expiry,less time for stock price to move hence lower value of option.

### Q3. Delta

What does a call delta near 0 mean, and what does a delta near 1 mean? How would you use delta to hedge a position of 100 calls?

**Your answer:**

The price of call option barely changes when stock price changes by rupee 1,out of the money

The price of call option changes by rupee 1 when stock price changes by rupee 1,in the money

Suppose delta is 0.5

Owning 100 calls=100\*0.5=50 shares

So we will bu 50 put options.

&nbsp;

---

## Part 3: Implied volatility and the smile

### Q4. The shape of the smile

Black-Scholes assumes one constant volatility, so implied volatility would plot as a flat line. What shape did you see in your chart instead? Give one reason why traders might pay more for options on one side of the market than the other.

**Your answer:**

*(write here)*

---

## Part 4: Was VIX a fair price for risk?

### Q5. The key question

On average, did VIX overstate or understate the volatility that actually happened? Did selling the straddle earn a premium over the years? Does the worst month change how you feel about the strategy? Quote your average premium, average payoff, win rate and worst month.

**Your answer:**

*overstate*

Yes

8.05%,3.53%,94.24,April

### Q6. Shaky assumptions

Name two Black-Scholes assumptions that this experiment shows to be shaky. Point to specific evidence in your plots for each one.

**Your answer:**

*Constant volatility-smile curve*

VIX overstates the realized volatility(data)

---

## Extension (optional)

### Q7. What you tested

If you did an extension (a different strategy, a before-and-after-2021 split, or different strikes), describe what you tested and what you found. Include at least one number from your results.

**Your answer:**

*(write here)*

---

## Final write-up (about one page)

### Q8. Where did Black-Scholes work, and where didn't it?

Draw on your results from Parts 2 to 4\. A strong answer uses numbers from your own results and names the specific assumptions that broke.

**Your answer:**

*It worked well in:*

The calculated call and put prices satisfied $C-P=S-K{e}^{-rT}$, with almost zero difference between both sides. This supports the mathematical consistency of the model. (nearly 0\)

The numerical delta and analytical delta were nearly equal, showing that the model's sensitivity calculations were working correctly.&nbsp;

Numerical Delta: 0.9530328551477396

Analytical Delta: 0.9530328841692542

&nbsp;

Call prices increased as the stock price and volatility increased, which is consistent with expected option-price behaviour.&nbsp;

It did not work in:

Black–Scholes uses a fixed volatility value to calculate option prices. However, in Part 4, average VIX was higher than average realized volatility, showing that expected volatility did not perfectly match actual volatility.&nbsp;

&nbsp;

&nbsp;