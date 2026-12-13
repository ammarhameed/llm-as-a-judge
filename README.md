# What the judge did, counted out

One model writes an answer. A second model says keep it or throw it away. The second model does not rewrite the answer. It only filters.

I ran that setup on GPQA Diamond (graduate-level science) and GSM8K (grade-school math). This page is the counted version. I will publish more details soon.

Open [`out-of-100.html`](out-of-100.html) in a browser. There is a 100-question calculator at the bottom.

## What you will see

- A rounded 100-question example: 85 already right, 15 already wrong.
- Close to the reference-free GPQA run: the judge keeps about 80 of the 85 correct answers and about 7 of the 15 wrong ones. Users get 80 correct answers out of 87 that ship.
- The actual GPQA table (890 generator answers, 887 usable judge replies): 713 kept-and-right, 42 good ones thrown out, 61 bad ones kept. Conditional delivery is 713/887 = 80.4%. Operational delivery is 713/890 = 80.1%.
- GSM8K on 500 questions, where shipping everything already gave 484 correct answers.
- A max-effort case where most missing verdicts hit an output-token cap, so nothing ships.

The judge does not fix an answer. It filters it. The share of shipped answers that are correct can go up while the number of correct answers users receive goes down.

## Calculator presets

The boxes count 100 questions.

- **No judge:** every answer ships.
- **No reference:** close to Luna without a verified answer in the prompt.
- **With reference:** uses the measured keep-good and catch-bad rates together (about 100% and 96%). Those two rates do not sit on the strictness slider at once.
- **Strict:** catches more wrong answers and also blocks more right ones.
- **Flaky:** usable replies drop to 64%, near maximum-effort on the frozen 282.

## Notes

- These are the models, prompts, and samples I ran. They are not a ranking of all judges.
- The 282-answer effort slice is half correct and half incorrect on purpose. Its raw rates are not the natural GPQA mix.
- A missing verdict is not the same as “the judge said no.” That answer does not ship.
- GPQA question text is not on this page. GPQA Diamond is from Rein and colleagues (CC BY 4.0). GSM8K is from Cobbe and colleagues.

## Credit

I wrote the experiment code and this page with Cursor and GPT. The counts come from the API runs, not from those tools.
