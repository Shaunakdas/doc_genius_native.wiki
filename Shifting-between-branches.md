## `expo` to `integrated`
* copy `/pure` folder contents to `../pure_backup`
* shift to integrated branch
```
git checkout integrated
```
* Make a branch integrated_sync_DDMMM
```
git checkout -b integrated_sync_15Dec
```
* Compare differences between `/pure` and `../pure_backup` folder
```
cd .. && diff -rq genius_app/pure pure_backup
```
> Ignore differences related `App.js` and `App.test.js`
* Delete everything from `/pure` and copy from `../pure_backup` folder