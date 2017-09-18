There are two ways to enter teams, judges, rooms, and debaters: Manually entering individually or importing data in batches. In most cases, the batch import is probably easier. However, you may need to enter data manually to add one or two teams at a time, or to fix any errors that may have occurred when importing data in bulk.

## Batch Data Import

To import data in bulk: First, navigate to the "File Data Upload" link under the "Admin" section of the navigation menu:

![MIT-Tab Navigation Menu](https://i.imgur.com/0uXbyb1)

Then, you should see a page where you can add a file for judges, rooms and teams:

![MIT-Tab Data Import Page](https://i.imgur.com/2VT9nv1)

You can upload xlsx files through this page to import data in bulk.

**NOTE:** The files _must_ be `.xlsx` files. Not `.xls`, `.csv`, or anything similar

**NOTE:** All data in the first row will be ignored. That row is assumed to be a header row.

Here is the format of the .xlsx file:

* = required field

### Teams (and Debaters)

**NOTE:** Debaters will automatically be created from this sheet, too.

Team's Name
Team's School. If the team is a hybrid, use the school they're protected from
Team Seed - "Full", "Half", "Free", or leave blank for Unseeded
Debater 1 Name - If the team is an ironman, place the debater's info here
Debater 1 Varsity/Novice - "Novice", "Nov", or "N", to mark debater as novice. Otherwise they will be marked as varsity
Debater 1 Phone Number - can be blank
Debater 1 Provider - can be blank
Debater 2 Name - if ironman, leave blank
Debater 2 Varsity/Novice
Debater 2 Phone
Debater 2 Provider

| Name* | School* (If hybrid, use school whose protection they take) | Seed ("Half", "Full", "Free", or empty) | Debater 1 Name* | Debater 1 Phone Number | Debater 1 Phone Provider | Debater 2 Name* (leave blank for iron-person) | Debater 2 Phone Number | Debater 2 Phone Provider |
|-------|------------------------------------------------------------|-----------------------------------------|-----------------|------------------------|--------------------------|-----------------------------------------------|------------------------|--------------------------|

### Judges

Judge's Name
Judge's Rank (Decimial Value from 0-100)
Judge's Phone Number (can be blank)
Judge's Provider (can be blank)
Affiliated schools, one per column, using as many additional columns as needed

### Rooms

Room Name
Room Rank (Decimal Value from 0-100)
The first row is assumed to be a header row - it will not be read

## Manual Data Entry