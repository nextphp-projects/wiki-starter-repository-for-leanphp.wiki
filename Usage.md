### Usage
Here's a simple example to get you started, demonstrating how to set up a route and handle it through a controller:

**Define a Route in routes.php:**
```
$router->get('users', 'UserController', 'getAllUsers');
```

**Define a Route in routes.php:**
```
$router->get('users', 'UserController', 'getAllUsers');
```

**Implement the Controller Method:In UserController.php:**
```
public function getAllUsers($request, $response) {
    try {
        $users = $this->userModel->getAll();
        $response->withJson(['data' => $users])->send();
    } catch (Exception $e) {
        $this->errorHandler->handle($e);
    }
}
```

**Implement the Model Method:In UserModel.php:**
```
public function getAll() {
    // Assume $db is your database connection
    return $db->query("SELECT * FROM users")->fetchAll(PDO::FETCH_ASSOC);
}
```

**Define Environment File**

In LeanPHP, configuring your environment is straightforward. You simply specify which environment file to load in `index.php`:

```php
$envFile = '.env.local';
```

**Configure Environment File**

```
APP_NAME=LeanPHP

APP_FOLDER=/leanphp/
APP_ENV=production
APP_SECRET=
APP_DEBUG=false
APP_URL=https://localhost

DB_DRIVER=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=leanphp
DB_USERNAME="root"
DB_PASSWORD=

```