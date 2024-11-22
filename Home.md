Welcome to the BusinessCentral.Sentinel wiki!


Ideas for some more Rules:
- Cronus should get deleted in production, latest after golive
- Contoso Demo Extensions should get uninstalled from production
- Extensions that are installed by default by Microsoft, and are unused, should get uninstalled
- Inform about users with Super permissions
- Extensions with publisher "Default Publisher" make an unprofessional impression, was this intentional?
- Excessive Change log usage reduced performance and makes the DB grow fast (Document/ledger tables)
- No Change Log is probably not intentional, having it enabled for Setup Tables makes sense.
- Retention policies should be configured
- Warn on huge tables/ quick data growth
- Consider configuring non-posting numberseries to allow gaps to increase performance
- Consider enabling Tri-State Locking feature to increase performance
- Consider setting up reports 299, 499, 6651, 6661 to delete old posted documents to prevent the database from overgrowing