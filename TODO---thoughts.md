## Meeting notes from last seminar:

1. ~~manager-player association~~
2. equals/hashcode based on id - ask Adamek
3. advanced javax.validation
4. update tests
5. ~~2 dirrectional mapping manager-team~~
6. key-value enum

### notes (Honza):

1. done
2. I have already meet the case when equals/hashcode based on id caused trouble (adding entity into hashset before persist). I have updated equals and hashcode of player and team entity, please review.
3. Added validation for Manager class and some minor stuff to others (NotNull jerseyNumber ...)
4. Updated TeamTest, now working on PlayerInfo test, some additional thoughts:
 1. Either remove @Transactional if you don't use entity manager in tests, or add @Rollback(false) (discussed on seminar)
 2. ClubTest uses method of tested entity in after method (clubDao.deleteClub) - Generally, I don't thing that is good practice - if deleteClub is not working whole testclass might stop working
 3. ManagerTest - removing @Transactional reveals uniqueConstraintViolation - each test stores manager with the same email
 4. PlayerTest - was OK but I have added unique constraint on player.email which now causes the same problem as 4.iii
5. done, added mappedBy
6. not done

## TODO:

* **update tests**
* **review/update equlas/hashcode**
* add javax.Validation annotations to other classes