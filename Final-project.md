# Organization

* format of submission: a self-contained folder (having a code, data and output subfolder), shared through Dropbox, Google Drive or a zipped folder in email. Please use my **paljenczy@gmail.com** address to share your work.
* **Deadline: February 18th, 12:00 (noon)**
    - Late submissions are penalized by subtracting 20% from the total points each hour after the deadline. That is, handing in a project that scores 86% at 12:30 will result in a final score of 66%. Handing in the same project at 13:30 will mean a score of 46%.
* Consultation sessions
  * come with specific questions, describe what you've tried and what did not work
  * 8-10 AM February 10th, FT 808
  * 8-10 AM February 16th, FT 908
* after submitting the work, I will meet individually with all of you for approx. 5 minutes to discuss your code and give feedback. The date of this session will be determined later.
* I encourage you to get help from your colleagues, **however, mindless copying of each other's work will result in an F grade for all parties involved**. Discuss how to solve problems, but don't copy-paste someone else's solution.

# Part 1: Scraping NBA data with Python

Your task is to get game-level information for an NBA basketball team
(Portland TrailBlazers) for the regular season 2014-15. The team played 82 games.
We are going to scrape gamelog information and we will focus on
shots made and missed by players.

An example of a gamelog is [here](http://espn.go.com/nba/playbyplay?gameId=400579510&period=0).
We are going to write functions that take the individual game events and get
information out of them so that in the end we have a structured database.

## Roadmap

You have to organize our code into functions. Individual functions do one
specific task and you can test these functions individually by writing them,
giving them some example inputs and see if the output you get meet your
expectations. Read the description of the functions at the end to make sense
of why we need functions that are coming first: we are creating our own functions
and use them in each other.

## Functions to be written

Download the skeleton file from [here](https://github.com/paljenczy/progtools2-2016-winter/blob/master/code/final-project/download_data.py).
Some parts of some functions are already written for you to show the logic.

NOTE: if you try to run the supplied file as it is, you will run into errors.
Whichever function or part of function
is not yet written, COMMENT IT OUT (Spyder: highlight,
right click -> Comment/uncomment). Progress one step at a time, always
trying out functionality you are trying to implement. Always test with small
examples that your function does what you want it to do (give sample inputs
for which you know what the result should be).

This is a figure that shows how the functions are used in each other. Greens are completely written for you, in reds you have to fill in the details.

![](https://github.com/paljenczy/progtools2-2016-winter/blob/master/code/final-project/function-dependence.png)

### `BS`

NOTE: this function is written for you.

This function overcomes the annoying warning message delivered by Beautiful Soup.

### `soup_link`

NOTE: this function is written for you.

Takes a string as an input, a url. As an output, it returns a
Beautiful Soup object representing the HTML text.

### `get_players`

This function scrapes the roster of a team in a given year.
  * find the first occurence of "tr" tag with class attribute "colhead"
  * iterate on its siblings
    * get the text of each
    * you get the player's name by splitting on "," and getting the first element of the resulting list
    * note that the final sibling is not a player name ("Totals..."), don't include that

Return the names as a list of strings.
Try out your function by comparing the returned list's contents with the
list of players found in the webpage you are scraping.

### `parse_distance`

This function takes one input and parses the distance information if there
is any. Use a regex that matches one or more digits, then a dash (-) then
"foot". Use parenthesis around the expression that says "one or more digits"
so that in case of a match you can retrieve the information using `.groups()`.

Return the distance as an integer if there is any distance information in the
string and `None` otherwise.

### `parse_points_scored`

Determine based on the input text if 1, 2 or 3 points were scored.
If "three point" is in the string, then 3 points were scored. Otherwise
if "free throw" is in the string, 1 point was scored. In all other cases
two points were scored. Return the scored value as an integer.

### `parse_shot_success`

Determine if a shot was successful. If "makes" is in the string, return
"scores". Otherwise if "misses" or "blocks" is in the string, return
"misses". Otherwise return "not a shot". (Use the `"foo" in "foobar"`
to test if a string is contained in another string)

### `get_player_in_action`

This function has two inputs: a string describing an event and a list of
players. Write a for loop that walks through the list of players. For each
players we examine:

* if the player is present at the beginning of the string (first input to the
function), then return the player's name. Create a regex that examines
if the player's name is at the beginning of the string.
* otherwise if "blocks" is present in the string, the player was blocked
and cannot be found at the beginning of the string, but somewhere in the middle.
    * create a variable `trimmed_string`: delete the first word of string
        * do this by splitting the string, taking the second to last elements
        of the list then joining this with `" ".join`
    * create a new regex searching the player's name in `trimmed_string`.
    * return the player's name if found
* if we have not reached a `return` in the for loop, we should return
`"Not in team"`


### `extract_gamelog_row`

This is the most important function. It parses information contained in one
of the rows of the large gamelog table. An example gamelog table can be
seen [here](http://espn.go.com/nba/playbyplay?gameId=400579510&period=0).

The function has three inputs:
  * `row` which you can regard as a Beautiful soup object
  * `list_players` which is the list of players of the team we are interested in
  * `home_or_away`: a string that indicates if we are parsing the events of the
     home or the away team

First, create an empty dictionary `info_dict` to which we will collect all
the information we are interesed in

Then get the children of the `row`: these are the elements of a row in the table
  * turn this to a list called `pieces`

Timeout and End of quarter lines are special, they do not contain interesting
match events. Test if the length of `pieces` is less than 3. In this case,
return an empty dictionary.

Otherwise `pieces` should be a list of length 4: the four fields you
see in a gamelog row: time, event with away team, current score, event with
home team. Only one is interesting: if the team plays at home, the fourth element,
if away, the second element. Create a variable `game_event` that picks that
from `pieces`.

* get the text of `game_event` with `.get_text()`
* use the `.lstrip()` method to get rid of potential initial spaces in the text
* add the text to a key `text` in `info_dict`. This is largely for self-check
after you write out the data
* Determine player in action using your function `get_player_in_action`.
Use a key `player` in `info_dict`.
* Determine shot success with your function `parse_shot_success`. Use a key
`shot_success`.
* If the shot is successful, parse the points scored with your function
`parse_points_scored`. Create a key `points_scored` in `info_dict` and add
the parsed point value as value and 0 if the shot was not successful.
* use `parse_distance` to parse the distance information in the gamelog row
* create a key `distance` in `info_dict`
* if no distance information is returned, we can still say something in some
cases. NOTE: only apply these rules IF there is NO distance information
parsed.
    * if it is a "dunk", the distance is 0
    * if it is a layup, the distance is 1
    * if "tip shot" is contained in the text, distance is 1
    * if "three point" is contained in the text, distance is 23
* return `info_dict`

### `structure_gamelog_info`

This function takes a game and walks through its lines. For each line, it applies
the `extract_gamelog_row` function to extract information.

* substitute the first argument `game_id` to the link, then use `soup_link`
to get a BeautifulSoup object

If you go to a gamelog and look at a row with Inspect element, you'll see
that a row is in a "tr" tag that has a `class` attribute that contains "even" or "odd"

* create a regex that matches either "even" or "odd"
* use `.findAll` to search for such parts of the page, using the
just-created regex
* walk through the found elements which are the rows of the gamelog
  * for each row, create an `info_dict` variable that will be calculated by
`extract_gamelog_row`
  * if `info_dict` has length 0, continue
  * if the player is "Not in team", continue
  * add the `game_id` variable's value to a key `"game_id"` into `info_dict`
  * append this dict to a previously created `list_info_dicts` list

* after the walking-through is done use turn `list_info_dicts` to a
Pandas data frame and return it

### `parse_all_games`

NOTE: this function is completely written for you
This function uses all others before. Observe how it works

* walks through each game and parses the gamelog information
* it collects individual games to dataframes which are in turn collected
to a list
* after collecting all information, it returns that in one big data frame

## Using the functions

At the end of the file, you should use your functions to get the
data. Always test small parts, individual functions before you are running
the whole scraping process: always comment out whatever is not needed
or not completed at the moment.

After testing that everything works:
* get the list of players using `get_players`
* Download a file containing game ids and home/away information for each game
  from [here](https://github.com/paljenczy/progtools2-2016-winter/blob/master/data/final-project/gameids_por_2015.csv). Put this into your data folder.
  Read in the game id file with Pandas's `read_csv` function to a data frame
* using `parse_all_games` with the two inputs scrape all games to a data frame
* save the data frame to the data folder using `.to_csv`
  to a file called "all_games_por_2015.csv"

# Part 2: Analysis of shooting from distances

Consider the file `data_analysis.py`, download it from [here](https://github.com/paljenczy/progtools2-2016-winter/blob/master/code/final-project/analyze_shooting_data.py).

1. Read in the data you have collected (all_games_por_2015.csv) with `pandas` to a data frame.
  * select rows with non-missing distance variable and make a copy of the
  data frame to create a new dataframe. Use this in the followings.
  * turn distance to an integer using `.apply(int)`
  * select only rows where distance is at most 30

2. Create a bar chart of shot frequency by distance.
  * write the function `plot_freq_by_distance`
    * two inputs: `df` a data frame and `filename`: a filename to save the plot to
    * create a series by grouping `df` by distance and counting the
        entries (each row is a shot)
    * create a bar plot and save the figure to `filename`
  * use the function to save the figure to the folder "../output" (you should create it first)

3. Calculate shot success probability by distance and display it.
  * write the function `plot_prob_success_by_distance`
    * two inputs: `df` a data frame and `filename`: a filename to save the plot to
    * create a new variable in `df`: `is_shot_successful` by applying a function
        (to be written as well) that returns 1 if the shot was successful and 0
        if not
        * use the `.apply` on the column `shot_success` to generate this new variable
    * group by distance and calculate the mean of `is_shot_successful` to get the probability of success for each distance
    * create a line plot and save it to `filename`
  * use the function to save the figure to the folder "../output" (you should create it first)

After generating the figures, put them to a document (Word or pdf) and describe
in 2-3 sentences the patterns that you observe based on the figures.
This document should also be in the output folder.