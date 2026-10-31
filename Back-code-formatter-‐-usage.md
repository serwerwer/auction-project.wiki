### Check the formatting (doesn't change anything)
python -m black --check .

### See what black would change 
python -m black --diff .

### Reformat the code 
python -m black .

(. at the end indicates that the command should be run on all files in the directory)