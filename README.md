# Erin Bednarik

[LinkedIn](https://www.linkedin.com/in/erin-bednarik-rhia-214a271a5/) · [Email](mailto:U6062992@UTAH.EDU)

I’m a Business Data Analyst at University of Utah Health and a Registered Health Information Administrator (RHIA). I build SQL reporting tools and Tableau dashboards for revenue cycle, health information management, and patient access teams. I work with those teams to define what to measure and design reports they can use in their day-to-day work.

My background in healthcare informatics and Epic workflows shapes how I approach dashboard design. I start with the decision someone needs to make, then work backward to the data they need and the actions they should be able to take.

## Featured project · PBS Utah Donor Intelligence

*MSBA group capstone · Retool · Fundraising analytics*

After federal funding cuts, PBS Utah needed a way to decide where its fundraising team could make the most of its time. Our capstone set out to identify which donors were likely to reach $1,200 in annual giving and which current major donors were at risk of falling below that mark. We evaluated prospect rankings at 1,000 names, about as many as the outreach team could work in a year.

In our final backtests, ranking by prior-year giving identified 75.4% of next-year major donors in the top 1,000. A simple rule that prioritized former major donors captured 81.6%, close to the predictive model’s 82.1%. That was the hardest point in the project. We had a better prospect ranking, but the modest gain over a simple rule gave us little reason to expect it would close much of the funding gap. We widened the analysis to look at retention. In the case data, new major donors added about $111,000 a year while giving from existing major donors fell by about $113,000. That pointed us toward protecting existing major gifts alongside finding new ones.

That finding shaped the dashboard and calling workflow I designed. The Retool queue puts the highest-priority retention cases first, then surfaces promising prospects. It also addresses a gap in the outreach workflow we studied. Fundraisers needed a shared place to record what happened after they picked up the phone. From the queue, they can open a donor’s profile, log a call and its outcome, add notes, schedule a follow-up, or record a gift. Retool saves those actions to the database, so the next person opening the queue can see what happened and what’s due. That closes the loop between deciding who to contact and recording the outcome.

I learned to judge an analytical result by the decision it changes. Comparing the model with a rule fundraisers could already use made the size of the gain clear. Looking beyond the original question helped us find a stronger recommendation for where to spend the next hour of outreach.

![Donor Calling Work Queue showing at-risk donors, assignments, and follow-up dates](images/pbs-donor-work-queue.png)

*Donor Calling Work Queue using synthetic demo data.*

[Read the capstone case study](pbs-utah-donor-intelligence/README.md) · [Explore the team repository](https://github.com/Ben-jamin-H/MSBA-Capstone-Case-Group-Work)

### Individual notebooks

- [Exploratory data analysis](pbs-utah-donor-intelligence/individual-eda.md) — I examined which giving patterns preceded major-donor conversion, checked for leakage, and used donor-clustered intervals to evaluate how stable the patterns were.
- [Predictive modeling](pbs-utah-donor-intelligence/individual-modeling.qmd) — I evaluated a logistic regression against prior-year giving, separated former major donors from donors who had never reached that level, and documented how to score prospects with contact flags switched off.

## Project: [Credit Default Risk Prediction](https://github.com/u6062992/home-credit-project)

This project demonstrates an end-to-end machine learning workflow designed to predict the likelihood of credit default. The analysis integrates multiple data sources, applies extensive feature engineering, and evaluates models using best practices for imbalanced classification.

A key focus of the project is not only model performance, but also interpretability and insight generation. The distribution of predicted default probabilities (shown below) highlights how the model differentiates between low- and high-risk applicants, providing a more nuanced understanding than a simple binary classification.

The final model, an optimized XGBoost classifier with downsampling, achieved an AUC of 0.751 on the Kaggle leaderboard. This performance reflects strong generalization and demonstrates the effectiveness of combining feature engineering, data integration, and thoughtful validation strategies.

![Distribution of predicted credit default probabilities](images/distribution%20graph.png)
