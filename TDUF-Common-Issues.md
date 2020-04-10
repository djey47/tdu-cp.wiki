# Database Editor Common Issues

## Database paths are invalid or missing controls

Both game and database directory have to be valid; in some rare cases those can be corrupted. There are 2 ways of solving it:

### Reset TDUF configuration
In TDUF Database Editor, **Settings** bar, **Advanced...**, **Clear settings**

### Fix TDUF configuration by yourself
Edit to fix following file *C:\Users\YOU\\.tduf\tduf.properties* with text editor. Make necessary changes.

## Displayed data is corrupted / database can't be loaded

### Reset database cache

For optimization and debugging reasons, internally TDUF works with JSON files of TDU database; those might get corrupted and need to be generated again from BNK files.

* In TDUF Database Editor, **Settings** bar, **Advanced...**, **Clear database cache**
* Reload database.

### Check and fix database

If previous resolution step did not solve the issue, you may use check and fix features of Database Editor. More info here [[GUI|TDUF-Database-Editor]] or here [[CLI|TDUF-Check-Fix-Database]].
