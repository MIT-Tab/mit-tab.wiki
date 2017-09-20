MIT-Tab's TabSetting module allows tournaments to modify the internal logic of how mit-tab works. This article will document ways that you can use tab settings to improve your tournament.

For each of the modifications below, you will have to know how to create or modify a tab setting. In order to do that, first, navigate to the admin interface in the navigation menu ("Admin" > "Admin Interface")

![Navbar](https://i.imgur.com/6fZ1PRa.png)

You will then be taken to a page titled "Site administration". On that page, click the "Tab settingss" (sic) link. You should now be on a page with the heading "Select tab settings to change" that looks like this:

![Tab Settings list](https://i.imgur.com/UZb2wC1.png)

### Modifying a Tab Setting

To edit a tab setting, click on the one that you want to modify and change the "value" attribute

### Creating a Tab Setting

To create a tab setting, click the "Add tab settings" button in the top right corner of the page. The "key" should be the (case-sensitive) name of the setting, and the "value" should be the desired value for the setting

## Running a Tournament with a Non-Standard number of rounds

To run a tournament that has more/less than 5 round, change the value of the `tot_rounds` setting to the number of rounds. If you don't do this, the gov/opp count optimization will not work, and pairings may get messed up.

## Dropping a Team with Average Speaks

By default, when teams forfeit, they are given speaks of 0 and ranks of 7. To override this behaviour, create a tab_setting with the key `lenient_late` and the value `1`

## Modifying the Pairing Algorithm