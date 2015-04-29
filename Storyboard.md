Our app will enable users to study patterns in Supreme Court voting, centered on individual justices.

Sample "snapshot" of our proposed app:

![](https://github.com/CSE512-15S/a3-jbare-sonyaa-tws10/blob/8217971e9d0cc0d01f733d1f4a2095f38f09c37f/images/storyboard_example.jpg)

Overview:

![](https://github.com/CSE512-15S/a3-jbare-sonyaa-tws10/blob/8217971e9d0cc0d01f733d1f4a2095f38f09c37f/images/storyboard_overview.jpg)

Main view (4) shows the voting results for a given case/justice. Each vote is denoted by a small square. The color of the square represents if the vote was conservative or liberal (see Legend (5)). On the left of the main view is the case information bar (3), which allows to view the name of each case by clicking on the "info" icon. The cases are sorted chronologically. The header of the main view (2) shows justice names (sorted by seniority), which are clickable. Clicking on a name will show the justice-centered view (7): the running total of each justice's votes, based on conservative/liberal or majority/minority (changeable with (8)). The x-axis of the justice-centered view spans the length of the service for that particular judge. The justice-centered view also shows the selected judge's name, which is a link that takes the user to the justice's Wikipedia page. 

The main view shows 100 cases. The data shown in the main view can be filtered by vote configurations (6), and paged by time (1). In the event that in the selected time period one of the justices was replaced by another, the main view changes slightly, allowing the user to see the replacement:

![](https://github.com/CSE512-15S/a3-jbare-sonyaa-tws10/blob/8217971e9d0cc0d01f733d1f4a2095f38f09c37f/images/storyboard_justice_change.jpg)