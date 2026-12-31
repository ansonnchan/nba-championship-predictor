# NBA Title Odds
 
Live championship odds from a game model and Monte Carlo simulation.
 
## Product view
- A table of each team's chance to make the playoffs, reach the Finals and win the title.
- A chart of how those odds move through the season.
- **Later:** "what if" scenarios (a star is injured, a trade happens).
 
## Technical spec
**Stack:** Python, pandas, nba_api, scikit-learn, XGBoost, Streamlit.
 
**Pipeline:** fetch -> features -> game model -> season and playoff simulation -> dashboard
 
**Data**
- Games and team ratings by season (advanced ratings from about 1996-97)
- Past playoffs: seeds, series results, opponent ratings, champions
- Rosters and player stats; injuries need a separate source
 
**Features** (differences between the two teams)
- Net, offensive and defensive rating; strength of schedule
- Seed and home court
- Rest days
- Star power: combined impact of the top 3 players, and their availability
- Playoff experience
 
**Model**
- Predict the probability of winning one game
- Baselines: better record wins; Elo
- Then logistic regression, then XGBoost
 
**Simulation (10,000+ runs)**
1. Play out the remaining regular season
2. Apply tiebreakers (simplified in v1) and the play-in
3. Play each best-of-7 series with 2-2-1-1-1 home court
4. Count how often each team reaches each round
 
**Evaluation**
- Walk-forward backtest: train on earlier seasons, test on the next
- Log loss, Brier score, calibration
- Use only information available before each game, to avoid leakage
- Champions alone are too few to judge accuracy, so score games and series
 
## Milestones
1. Data pull and cache
2. Elo baseline and simulator
3. Better features and models, backtested
4. Dashboard with daily updates
 
## Open questions
- How to measure star power
- How to handle injuries and trades
- How much the playoffs differ from the regular season
 
