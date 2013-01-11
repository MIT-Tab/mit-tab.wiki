Before your tournament you will need to set up the program and enter all of your information into it.  You need to do this once, and then the rest of the tournament it should "just work".

# Setting up the Server
Before you begin you will need to have the server set up so that you can access it. You can either contact jolynch@mit.edu and he will set it up for you or you can run the code base locally and run your own server.  Either way you will need to set the passwords for the following users:

1. tab - The tab director of the tournament.  This user has permissions to change literally anything and everything including pairing rounds, restoring from backups, etc ...
2. entry - The data entry login.  This user has permissions to enter round results, add teams, add debaters, etc ...

# Entering Registration Information
From the home page you can add and view all _Schools, Judges, Teams, Debaters, and Rooms_.  To enter information quickly, you should have multiple people reading through your registration information and entering it into the program at any given moment.

[[list_add_bar.png]]
### Schools
1. Name - Name of the school, e.g. "Yale"

### Judges
1. Name - Name of the judge.
2. Rank - A number from 0.0 - 99.99 that represents the relative ranking of this judge.  Higher is a "better" judge.
3. Affiliated Schools - A list of schools that this judge should be unable to judge.  **Use this for team scratches as well as multiple affiliations**
4. Phone and Provider - Phone number and provider for texting, this isn't really production ready so we just use the phone number field as a way to quickly pull up a judge's information.

### Teams
1. Name - Name of the team, e.g. "Yale A"
2. School - School that this team should be protected from in pairing, if you are entering a hybrid select the team that has protection.
3. Debaters - The debaters on this team, up to two debaters may be chosen and you can add a debater directly (instead of having to enter them separately) using the button to the right of the selection box.  If you select one debater then the program will treat the team as an iron man team.
4. Seed - The seed of the team, used during the first round pairing.
5. Checked in - If this box is checked then any rounds you pair will include this team in the pairing. Uncheck this if you want the team to not be paired into the rounds.
6. Scratch Count - Used for generating a form that allows you to immediately add scratches.  Feel free to put zero and add scratches later (they can be added from either the judge page or the team page at any time).

### Debaters
1. Name - Name of the debater, e.g. "Matt Smith".
2. Phone and Provider - Phone number and provider for texting, this isn't really production ready so we just use the phone number field as a way to quickly pull up a debater's information.
3. Novice status - Varsity or novice, used by the program to determine novice team/debater rankings.

### Rooms
1. Name - Name of the room.
2. Rank -  A number from 0.0 - 99.99 that represents the relative ranking of this room.  Higher is a "better" room, and higher ranked rooms will be paired in before other rooms.  **You can use ranks to "check out" a room by changing rooms that you don't want to use to 0**

# Backing Up
MIT-TAB supports the concept of "backups" which allow you to create full backups of the state of your tournament at any given moment.  Treat your tournament like a final paper: save early, and save often.  That way if you ever need to restore, you have lots of options.

You will automatically get backups before and after each pairing event, labeled with the round number.  If you manually backup a timestamp will be appended to the name so that you can tell which is which.  Eventually we plan to support arbitrary naming, but that is not ready yet.  

Use cases:

1. You pair a round but need to re-pair because teams showed up that were checked out, or a bunch of judges show up late, etc ...

2. If you download the backups it can also serve as a crash prevention system.  If for whatever reason your server goes down, you can start up your tournament on another computer using the downloaded backup file.

