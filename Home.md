Welcome to the xampp_error wiki!

xampp error:
Warning in .\libraries\classes\Dbal\DbiMysqli.php#209
 mysqli::query(): (HY000/1034): Index for table 'global_priv' is corrupt; try to repair it

Backtrace

DbiMysqli.php#209: mysqli->query(
string 'SELECT 1 FROM mysql.user LIMIT 1',
integer 0,
)
DatabaseInterface.php#219: PhpMyAdmin\Dbal\DbiMysqli->realQuery(
string 'SELECT 1 FROM mysql.user LIMIT 1',
,
integer 0,
)
DatabaseInterface.php#1713: PhpMyAdmin\DatabaseInterface->tryQuery(string 'SELECT 1 FROM mysql.user LIMIT 1')
Menu.php#464: PhpMyAdmin\DatabaseInterface->isSuperUser()
Menu.php#97: PhpMyAdmin\Menu->getServerTabs()
Menu.php#72: PhpMyAdmin\Menu->getMenu()
ResponseRenderer.php#332: PhpMyAdmin\Menu->getDisplay()
ResponseRenderer.php#409: PhpMyAdmin\ResponseRenderer->ajaxResponse()
PhpMyAdmin\ResponseRenderer->response()

Fix:
C:\xampp\mysql ( your xampp installation drive) and rename data folder to data_old thereafter create a new folder named data


MySql Config Browse (C:\xampp\mysql) data 

Next:
C:\xampp\mysql\backup , copy everything in the backup and paste inside newly created data directory. 

After that:
 C:\xampp\mysql\data_old , copy everything in data_old moreover paste inside the new data directory.
After the warning just click on Skip these file.

Consequently:

C:\xampp\mysql\data_old , copy ibdata1 .

So:

C:\xampp\mysql\data paste the copied ibdata1 inside newly created data directory.

xampp-control app (open it)or Double click it and start MySQL  and see the problem is solved.
