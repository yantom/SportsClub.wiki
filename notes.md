## tasks not tracked in trello

1. ~~manager-player association~~
2. equals/hashcode based on id - ask Adamek
3. ~~advanced javax.validation~~
4. update tests
 1. Either remove @Transactional if you don't use entity manager in tests, or add @Rollback(false) (discussed on seminar)
 2. ManagerTest - removing @Transactional reveals uniqueConstraintViolation - each test stores manager with the same email
 3. PlayerTest - was OK but I have added unique constraint on player.email which now causes the same problem as 4.ii
5. ~~2 dirrectional mapping manager-team~~
6. ~~key-value enum~~

## things to discuss