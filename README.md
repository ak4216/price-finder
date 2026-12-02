# Price Finder

My app helps indie game studios decide pricing by analyzing and comparing prices of similar games.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
Small game developer studios might be unsure about what to price their new game on launch. This app helps them analyze studios who have released similar games based on genre, ratings, etc. This data gives them a better idea of what similar games were priced at upon launch. 

## What it does
My app answers three questions:
1. **Market price:** What do games in the studio’s genre cost, and has that changed over the years? 
2. **Ratings:** In that genre, do more expensive games get better or worse ratings? 
3. **Costs:** For a genre of games, what are the median costs of games grouped by their setting (fantast, sci-fi, etc.) ?

    
## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- I used the GEMINI API key as my outside tool to read through all the short descriptions and sort them into different categories based on the settings of the game. It then gives you the median prices for those categories. 

## How to run it
1. Open price_finder from this repository. 
2. Put steam_games.csv in your Google Drive in the same folder as the notebook.
3. Get a free Gemini API key. In Colab, click the key icon and add a secret named GOOGLE_API_KEY with your key as its value, and turn on Notebook access.
4. Adjust the genre inputs to your choosing based on what style of game you are trying to launch.
5. Choose runtime -> run all. The last tab will take around 2-3 minutes to finish running. 

## Example output
Subquestion 2- Do cheaper or more expensive games perform better for a given genre? 
Median rating of cheaper games: 86.0
Median rating of more expensive games: 89.0


## AI Use Disclosure

* **I used AI tools while completing this work:** Yes
  * **Tools used: Claude:**
  * **What I asked AI for: I used Claude to help me understand what the outside tool will help me with. For example, I was having trouble figuring out how to get the Gemini API key to apply to each game in the data set **
  * **What I added, changed, or fixed in the AI's output : For all code, I asked the AIs to explain the concepts to me first. If I still did not undestand what to do, I would ask it for guidance and then implement what it said.**
  * **What I designed and wrote entirely myself: I wrote all the code myself, the AI was used to explain and sometimes walk me through how to do the code.**
* **I understand every line of code I am submitting:** Yes

## Author
Aayush Kumar
