Ghost Commit — Hard

Core story
A developer named Arin Vale left an infrastructure team after an unexplained deployment incident.
Before leaving, Arin supposedly cleaned his repository and removed everything related to an old deployment system.
Months later, the security team recovered an old repository archive.
The current branch looks clean.
But the repository contains evidence that something was deliberately removed.
The challenge description given to players could simply be:

"The repository was cleaned before the handover. The developer insisted nothing important remained. Find out what was actually removed."

Final solve chain

                 Encrypted 7z
                     │
                     ▼
              Git repository
                     │
                     ▼
               Current branch
                     │
                     ▼
             Inspect Git history
                     │
          ┌──────────┴──────────┐
          │                     │
      normal history        suspicious cleanup
                                │
                                ▼
                         Deleted branch
                                │
                                ▼
                           git reflog
                                │
                                ▼
                         Dangling commit
                                │
                                ▼
                    Recover deleted artifact
                                │
                                ▼
                       Encoded credential
                                │
                                ▼
                     Credential reconstruction
                                │
                                ▼
                       Encrypted payload
                                │
                                ▼
                         Decrypt payload
                                │
                                ▼
                              FLAG



