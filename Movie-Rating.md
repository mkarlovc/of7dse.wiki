Get the latest [MovieLense](http://grouplens.org/datasets/movielens/) dataset:

## Get the data

* `wget http://files.grouplens.org/datasets/movielens/ml-latest.zip`
* `unzip ml-latest.zip`
* Extract unique user ids and save them into users.csv file: `sort -un -t, -k1,1 ../data/ml-latest/ratings.csv | cut -d',' -f1 > ../data/ml-latest/users.csv`

## Generate (fake) gender data 

* Get the number of users `wc -l ../data/ml-latest/users.csv`
* Randomly generate gender attribute for users: `for i in {1..247753}; do echo $(($RANDOM % 2)); done >> ../data/ml-latest/gender.csv` (0m2.546s). 247753 is the number of users (lines-1) determined in the previous step.
* Connect userId and gender: `paste -d',' users.csv gender.csv > users_gender.csv`
* Add gender attribute to ratings: ``