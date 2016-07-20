Get the latest [MovieLense](http://grouplens.org/datasets/movielens/) dataset:

* `wget http://files.grouplens.org/datasets/movielens/ml-latest.zip`
* `unzip ml-latest.zip`
* Extract unique user ids and save them into users.csv file: `sort -un -t, -k1,1 ../data/ml-latest/ratings.csv | cut -d',' -f1 > ../data/ml-latest/users.csv` 
* Get the number of users `wc -l ../data/ml-latest/users.csv`
* Randomly generate gender attribute for users: `for i in {1..247754}; do shuf -i 0-1 -n 1; done > ../data/ml-latest/gender.csv`. 247754 is the number of users (lines) determined in the previous step.