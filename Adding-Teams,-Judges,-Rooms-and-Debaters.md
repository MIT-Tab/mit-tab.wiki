There are two ways to enter teams, judges, rooms, and debaters: [Manually entering individually](wiki/Adding-Teams,-Judges,-Rooms-and-Debaters#manual-data-entry) or [importing data in batches](wiki/Adding-Teams,-Judges,-Rooms-and-Debaters#batch-data-import). In most cases, the batch import is probably easier. However, you may need to enter data manually to add one or two teams at a time, or to fix any errors that may have occurred when importing data in bulk.

# Batch Data Import

To import data in bulk: First, navigate to the "File Data Upload" link under the "Admin" section of the navigation menu:

![MIT-Tab Navigation Menu](https://i.imgur.com/0uXbyb1.png)

Then, you should see a page where you can add a file for judges, rooms and teams:

![MIT-Tab Data Import Page](https://i.imgur.com/2VT9nv1.png)

You can upload xlsx files through this page to import data in bulk.

**NOTE:** The files _must_ be `.xlsx` files. Not `.xls`, `.csv`, or anything similar

**NOTE:** All data in the first row will be ignored. That row is assumed to be a header row.

Here is the format of the .xlsx file:

* = required field

### Teams (and Debaters)

**NOTE:** Debaters will automatically be created from this sheet, too.

| Name* | School* (If hybrid, use school whose protection they take) | Seed ("Half", "Full", "Free", or empty) | Debater 1 Name* | Debater 1 Phone Number | Debater 1 Phone Provider | Debater 2 Name* (leave blank for iron-person) | Debater 2 Phone Number | Debater 2 Phone Provider |
|-------|------------------------------------------------------------|-----------------------------------------|-----------------|------------------------|--------------------------|-----------------------------------------------|------------------------|--------------------------|
|       |                                                            |                                         |                 |                        |                          |                                               |                        |                          |

### Judges

| Name* | Rank* (Decimal, 0-100) | Phone Number | Phone Provider | Afiliated Schools (fill in any number of columns, one per school) |
|-------|------------------------|--------------|----------------|-------------------------------------------------------------------|
|       |                        |              |                |                                                                   |

### Rooms

| Name* | Rank* (Decimal, 0-100) |
|-------|------------------------|
|       |                        |

# Manual Data Entry