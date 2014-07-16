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

On your remote git server you can enable ticket commit notes after **git push** actions.
 * copy bash script **vendors/git-post-receive-hook.sh** to **.git/hooks/post-receive**
 * edit **.git/config** on your server and add a new __tickets__ section like:
```bash
  [tickets]
    # url of your BEdita instance, add /tickets/noteHook path
    url = http://bedita.example.com/tickets/noteHook
    # BE user and password to save commit notes
    user = <bedita-user>
    passwd = <bedita-passwd>
    # repo logic name, same should be used on BEdita config (avoid '.')
    repo = <reponame>
```
If you have already a post-receive hook enabled you may want to merge your script with ```vendors/git-post-receive-hook.sh``` or launch it from your current script.

***
# BEdita configuration

On BEdita server instance add this configuration array to **bedita-app/config/bedita.cfg.php**:

```php
$config['scmIntegration'] = array (
       // logical reopsitory name, received from hook
       // svn: svn root folder name, i.e. repo in /var/svn/myrepo => myrepo
       // Avoid '.' in repo name!!
       '<reponame>' => array(
           // map scm commit user names to BEdita users...
           'users' => array(
                'stefano' => 'ste',
                'albert' => 'bato',
           )
           // Commit Web url - #REV is a placeholder for svn revision or git commit hash
           'commitUrl' => "http://svn.example.com/reponame/?rev=#REV", 
       ),
       '<reponame2>' => array(
            ....
        ),
        // which group should see commits? if empty or not set everybody see
        'groupVisible' => 'administrator'
);
```