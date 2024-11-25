Welcome to the BusinessCentral.Sentinel wiki!

Road Map:

- [ ] Setup to disable/set Severity per rule
- [ ] predefined page views to make filtering easier
- [ ] Some kind of notification setup, maybe email?
- [ ] Custom telemetry for the rules. I am not quite sure yet how to emit them the best way (like how often, batch vs directly)
- [ ] Job queue runner with automatic setup, and a rule informing about the Job queue for alerts missing
- [ ] A Card Page to view details about an alert in a better way (the list can get messy with longer descriptions)
- [ ] Create a Role Center to have a good overview over your environment and the Alerts
- [ ] Decide weather or not to separate the rule implementations to a second app to have the engine standalone
- Create more Rules:
  - [x] Cronus should get deleted in production, latest after golive
  - [x] Contoso Demo Extensions should get uninstalled from production
  - [ ] Extensions that are installed by default by Microsoft, and are unused, should get uninstalled
  - [x] Inform about users with Super permissions
  - [ ] Extensions with publisher "Default Publisher" make an unprofessional impression, was this intentional?
  - [ ] Excessive Change log usage reduced performance and makes the DB grow fast (Document/ledger tables)
  - [ ] No Change Log is probably not intentional, having it enabled for Setup Tables makes sense.
  - [ ] Retention policies should be configured
  - [ ] Warn on huge tables/ quick data growth
  - [x] Consider configuring non-posting numberseries to allow gaps to increase performance
  - [ ] Consider setting up reports 299, 499, 6651, 6661 to delete old posted documents to prevent the database from overgrowing