# COMP 370 Homework 4 - Dataset Exploration

## How big is the dataset?

**Commands used:**
```bash
wc -l clean_dialog.csv
ls -lh clean_dialog.csv

for structure: 

head -10 clean_dialog.csv

number of episodes: 

cut -d',' -f1 clean_dialog.csv | sort | uniq | wc -l

splits the first column into the different names of the title and then counts the amount of unique values 

Exploration: The dialogue is really hard to go thorugh, ts just a big block of text and seems like itll cause some problems when tryign to analyze 

GREP: 

grep -c "Twilight Sparkle" clean_dialog.csv
grep -c "Rarity" clean_dialog.csv
grep -c "Pinkie Pie" clean_dialog.csv
grep -c "Rainbow Dash" clean_dialog.csv
grep -c "Fluttershy" clean_dialog.csv
wc -l clean_dialog.csv

added all the greps and divided by the wc total


