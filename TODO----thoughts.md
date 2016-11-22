## Meeting notes from last seminar:

1. ~~manager-player association~~
2. equals/hashcode based on id - ask Adamek
3. advanced javax.validation
4. update tests
5. ~~2 dirrectional mapping manager-team~~
6. ~~key-value enum~~

### notes:

2. I have already meet the case when equals/hashcode based on id caused trouble (adding entity into hashset before persist). I have updated equals and hashcode of player and team entity, please review.
3. Added validation for Manager class and some minor stuff to others (NotNull, max, min jerseyNumber ...). Added **custom** @Past validation on Player DOB because Hibernate validator doesn't support LocalDate.
4. Updated TeamTest, now working on PlayerInfo test, some additional thoughts:
 1. Either remove @Transactional if you don't use entity manager in tests, or add @Rollback(false) (discussed on seminar)
 2. ManagerTest - removing @Transactional reveals uniqueConstraintViolation - each test stores manager with the same email
 3. PlayerTest - was OK but I have added unique constraint on player.email which now causes the same problem as 4.ii


## TODO:

* **update tests**
* **review/update equlas/hashcode**
* add javax.Validation annotations to other classes
* **start working on 2nd milestone**

## Things to discuss:

* return values of create (void / id / entity) and update (void / entity)
* renaming PlayerInfo to.. TeamPlayerAssociation?
* issue/tasks tracking? external app/github issues
* move association with teams and players from manager to club

# 2nd milestone progress