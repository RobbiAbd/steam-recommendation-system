# 🎮 Steam Games Recommendation System

A simple recommendation system that suggests Steam games to users based on their gaming history.

## What it does

- Analyzes Steam gaming data
- Recommends games using 3 different methods:
  - Popular games everyone plays
  - Games that similar users like  
  - Games similar to what you already play

## How to use

1. **Download the dataset**
   - Go to [Kaggle Steam Dataset](https://www.kaggle.com/tamber/steam-video-games)
   - Download `steam-200k.csv`

2. **Install requirements**
   ```bash
   pip install pandas numpy matplotlib
   ```

3. **Run the notebook**
   - Open `steam_recommendation_system.ipynb`
   - Run all cells
   - Try the recommendation function!

## Example

```python
# Get recommendations for a user
recommend_games_for_user('151603712')
```

Output:
```
🎮 Recommendations for User: 151603712

📚 Games you've played:
   • Counter-Strike: 156.2 hours
   • Team Fortress 2: 87.3 hours

🎯 New games we recommend:
   1. Left 4 Dead 2
   2. Portal 2  
   3. Half-Life 2
```

## Files

- `steam_recommendation_system.ipynb` - Main notebook with all the code
- `steam-200k.csv` - Dataset (download separately)
- `README.md` - This file

## What you'll learn

- How recommendation systems work
- Data cleaning and analysis with pandas
- Building user-item matrices
- Simple machine learning concepts

## Requirements

- Python 3.6+
- pandas
- numpy
- matplotlib

That's it! Simple and educational. Perfect for learning recommendation systems.