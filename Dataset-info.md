Dataset contains 36 justices, 8561 cases.

Important fields, their meaning and possible values:
(beware of nulls, they can be anywhere)

* **caseName** and **caseId**
* **dateDecision**
* **justiceName** and/or **justice** (that's the number)
* **direction** 1(conservative)/2(liberal) - for individual justices ([more details](http://supremecourtdatabase.org/documentation.php?var=direction))
* **decisionDirection**: 1/2/3: conservative/liberal/unspecifiable - for the court ([more details](http://supremecourtdatabase.org/documentation.php?var=decisionDirection))
* **vote** (opinions of individual justices, 1-8: [more details](http://supremecourtdatabase.org/documentation.php?var=vote))
* **majority**: 1(dissent)/2(majority) (whether the justice voted with majority or not, [more details](http://supremecourtdatabase.org/documentation.php?var=majority))
* **caseDisposition** 1-10: [more details] (http://supremecourtdatabase.org/documentation.php?var=caseDisposition)
* **partyWinning** 0(no favorable disposition for petitioning party apparent)/ 1(petitioning party received a favorable disposition)/ 2(favorable disposition for petitioning party unclear) ([more details](http://supremecourtdatabase.org/documentation.php?var=partyWinning))
* **issueArea** 1-14 ([more details](http://supremecourtdatabase.org/documentation.php?var=issueArea))
* **dissentDirection** 1(dissent and majority in opposite directions)/2(in the same direction) - very rarely dissent is in the same direction as majority, then we might not want to count that as dissent ([more details](http://supremecourtdatabase.org/documentation.php?var=decisionDirectionDissent))