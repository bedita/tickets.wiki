SCM Integration supports SVN and GIT.

# SVN configuration on server

To enable SCM integration you need to:
* place **bedita-svn-hook.php** (in _vendors_) and **bedita-svn-hook.conf.php** somewhere on your SVN server, for example in /usr/local/src
* edit **bedita-svn-hook.conf.php**, specify SVN repo path on filesystem and remote BEdita tickets url (should end with path **/tickets/noteHook**)
* edit post-commit script in _hooks_ folder inside your SVN repository adding a line like this
```bash
   # BEdita tickets integration
   /usr/bin/php -f /usr/local/src/bedita-svn/bedita-svn-hook.php "$1" "$2"
```

   where "$1" is repo name and "$2" the revision number

***

# GIT configuration on server

TODO


***
# BEdita configuration

On BEdita server instance add this configuration array to **bedita-app/config/bedita.cfg.php**:

```php
$config["scmIntegration"] = array (
        "system" => "svn", // "git" or "svn"
        // map scm commit user names to BEdita users...
        "users" => array(
                "stefano" => "ste",
                "albert" => "bato",
        ),
        // SVN Web base url to show commits - revision number should be appended at the end
        "commitBaseUrl" => "http://svn.example.com/reponame/?rev=",
        // which group should see commits? if empty or not set everybody see
        "groupVisible" => "administrator"
);
```