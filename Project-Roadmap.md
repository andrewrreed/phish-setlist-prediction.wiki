Summer Terr '19 starts on June 11 - lets get rollin'

## Data Sourcing
* Data to be collected from Phish.net API
* Stored in either a local or cloud hosted relational database
  * cloud hosted environment allows us to both access one copy whereas the other way we are working off local copies of each other
  * [AWS RDS free tier](https://aws.amazon.com/rds/free/) would suit our needs
* Data features to include:
  * Setlists: songs + song durations
  * Shows
  * Dates
  * Venues
  * etc

## Modeling Tasks
* Prior to a show, predict the entire sequence of songs in that show (opener --> setbreak --> encore)
* Prior to every song, predict which song will be played next. (ultimately will pull in live API data from .net for online learning)

## Web Application
* Platform to display predicted setlist prior to a show
* Platform to live update new prediction for next song after each song is played...in real time
* Platform where users can place predictions (opener, 3 songs, encore) for the next upcoming show, then compete against eachother, as well as our AI model. Ultimately all displayed on a public leaderboard





