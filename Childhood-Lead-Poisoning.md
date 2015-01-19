Matt Steiner:

Every child required to have a blood lead test.  Approx 15,000 children under 6 are tested each year in St. Louis City.  Every month, Health Dept gets a data dump in Excel of all the children tested for lead that month.  Non-de-duplicated data.

Prevalence: Total burden of disease
Incidence: Only new cases

Health dept has to run the numbers for both.

120,000 records of tests from 2003-2013.  Whatever numbers I'm running, I need to check if a child has been tested in the past and what the result was and I need an output field about if they've been tested and what their previous status was, so I can determine whether they are a new "incidence" case. (Not tested 5, tested 5 positive, tested 5 negative, not tested 10, tested 10 positive, tested 10 negative.)

Current way we're running these numbers requires a lot of work - would love a program to help him run prevalence and incidence data every month.  We also have to run for both 10 deciliters and 5 deciliters for each kid.

Also, what ways should the health department be presenting this data to the community at large.

Each child has a unique ID (DCN number).

Labs report childhood lead data every day to the State.  State constantly updates it.  Matt Steiner pulls the data down - it will be different no matter what time he grabs the data.

Multiple kids will have multiple tests - usually higher blood lead kids are tested more often b/c they may have case managers making sure they are tested.

Health Dept does some of the tests, hospitals, federal clinics, etc.  Which hospital, clinic, etc. is also a field that is being tracked, as well as how the test was paid for.

New incidents of lead poisoning can be helpful to know because sometimes new areas can pop up.  When you find out about a lead poisoned kid, the building division can go in and offer cleanup resources, remediation, etc.

Do you know if the child is new to the neighborhood?  No.  We can check previous years' addresses if a kid has been tested multiple times.

---

There is some python code available in an IPython notebook at https://github.com/snmishra/health-hack-weekend/blob/lead/lead_poisoning . To run this on your own computer, please use [Anaconda](http://continuum.io/downloads).

James Johnson has developed a SQL/VBA application that can be used with MS Access. This code is not available online yet.