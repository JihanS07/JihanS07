# Jihaan Sakariya

Economics and Computer Science at the University of Rochester, class of 2028.

I build things from first principles and check whether they work. Lately that means LLM agents, how
to evaluate them, and prediction models whose output feeds a real decision.

## Projects

**[hotel-overbooking](https://github.com/JihanS07/hotel-overbooking)**
Predicts which hotel bookings will cancel, then uses those probabilities to decide how many extra
bookings to accept for each night. The model trains on bookings that arrive before March 2017 and is
tested on the 32,829 that arrive later. Logistic regression reaches AUC 0.804 and Brier score 0.168,
against 0.242 for the base rate. A leak audit removed columns that give away the answer, such as
`reservation_status`, which matches the label exactly. I also wrote the logistic regression from
scratch in NumPy and checked it against scikit-learn. The backtest is honest about its size: overbooking
empties 0.27 percent fewer rooms, the gain comes from ten nights, and capacity is an assumption.
Every recommendation waits for a person to approve it.
`Python` `scikit-learn` `NumPy` `Backtesting`

**[text_to_sql_agent](https://github.com/JihanS07/text_to_sql_agent)**
An LLM agent that answers plain-English questions about SQL databases, written on the raw Claude API
with no agent framework. Most of the repo is the evaluation harness. It runs BIRD Mini-Dev (500
questions over 11 databases) and EHRSQL 2024, where the questions are about hospital records and
about a fifth have no answer in the data, so the agent also has to decline. Each configuration
changes one thing, and every accuracy comes with a confidence interval and a paired significance
test. The EHRSQL scorer is a port of the official one and agrees with it on all 2,330 validation and
test questions. Model runs are the next step.
`Python` `LLM agents` `Evals` `SQLite` `Inspect AI`

**[retrieval-engine](https://github.com/JihanS07/retrieval-engine)**
A small search engine built from an inverted index up: TF-IDF, BM25, SVD semantic search and a
hybrid of the two.
`Python` `Information retrieval` `NumPy`

**[English-Premier-League-Predictor](https://github.com/JihanS07/English-Premier-League-Predictor)**
Match outcome prediction with 15+ engineered features (Elo ratings, form, rest days, head to head)
and logistic regression, random forest and gradient boosting models. On seasons the models never
saw, the best one gets 55% accuracy against 46% for always picking the home team. I got there after
finding and fixing two data leaks that had pushed the score close to 100%.
`Python` `scikit-learn` `Feature engineering`

**[mysh](https://github.com/JihanS07/mysh)**
A Unix shell in C built on `fork`, `execvp`, `pipe` and `dup2`. It runs pipelines of any length
with redirection and quotes, and CI runs its 27 tests on Linux and macOS, also under AddressSanitizer.
`C` `Systems`

## Elsewhere

This summer I worked as a data science research assistant in Copenhagen, building a pipeline that
merged GPS bus telemetry, transit schedules and census data across 1,274 census tracts.

[LinkedIn](https://www.linkedin.com/in/jihaan-sakariya) · jsakariy@u.rochester.edu
