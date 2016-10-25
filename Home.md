Welcome to the SportsClub wiki!

Contributors:
Jan Tomášek, 422677
Simon Sudora, 461460
Andrej Boniš, 410433
David Končák, 410155

* Administrator can login, create/update/delete club, manager account and assign manager to club. He/she has also permissions for all operations provided to manager.
* Manager can login through credentials provided by Administrator, change his/her password and:
* ** Execute basic (CRUD) operations on teams (each is unique for particular age category)
* ** Execute basic (CRUD) operations on players
* ** Assign players to team
Each club is managed by one manager. Manager can manage more teams in one club where each team is specified by predefined age category. Each team has a roster of players listing their jersey numbers on the team. Player is allowed to be on the roster of a team one level above (i.e. a younger player can be on the team of a higher age group).

1.st milestone
Entity classes generated from Class diagram in Visual paradigm (teamwork)

DAO+Impl
Player - Simon
Team+PlayerInfo - Andrej
Manager - Jan
Club - David

Unit Tests
Player - David
Team+PlayerInfo - Jan
Manager - Andrej
Club - Simon


