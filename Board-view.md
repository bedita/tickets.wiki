# Board view

## Enable view

in `config/module.cfg.php` (create if missing) put
 
```php
$config['showBoard'] = true;
```

if you need to customize ticket statuses just redefine

```php
$config['ticketStatus'] = array(
    'new' => 'draft',
    'reopened' => 'draft',
    'assigned' => 'on',
    ....
);

$config['ticketBoard'] = array(
    'firstColumnName' => array(
        'orderBy' => 'modified',
        'loadMore' => true,
        'ticketStatus' => array(
            'new' => 6
        )
    ),
    'secondColumnName' => array(
        ...
    ),
    ...
);
```
