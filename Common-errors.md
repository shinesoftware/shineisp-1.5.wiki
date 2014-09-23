These page is dedicated to all the common errors:

### Database Connection Error

If you get these errors you have to set the **pdo.local.php** with the right credentials! see the [Database Configuration](https://github.com/shinesoftware/shineisp2/wiki/Database%20Configuration#setup-the-database-credentials)

> ( ! ) Fatal error: Uncaught exception 'Zend\ServiceManager\Exception\ServiceNotFoundException' with message 'Zend\ServiceManager\ServiceManager::get was unable to fetch or create an instance for Zend\Db\Adapter\Adapter' in .../vendor/zendframework/zendframework/library/Zend/ServiceManager/ServiceManager.php on line 529

> ( ! ) Zend\ServiceManager\Exception\ServiceNotFoundException: Zend\ServiceManager\ServiceManager::get was unable to fetch or create an instance for Zend\Db\Adapter\Adapter in .../vendor/zendframework/zendframework/library/Zend/ServiceManager/ServiceManager.php on line 529

### Directory Permissions

If you get the following error the problem are the directory permissions:

> File '/tmp/[TEMPORARY_NAME]' could not be renamed. An error occurred while processing the file.