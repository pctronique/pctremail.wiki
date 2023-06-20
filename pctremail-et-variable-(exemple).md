## Il est possible de mettre en place des variables dans les messages directement sur pctremail (il utilise la classe messageemail).

Le format de la variable par défaut {{NAME_VAR}}.

### Le code : 

[https://github.com/pctronique/pctremail/blob/main/project/www/example/pctremail/exemple8.php](https://github.com/pctronique/pctremail/blob/main/project/www/example/pctremail/exemple8.php)

![carbon (23)](https://github.com/pctronique/pctremail/assets/101115090/21beb51b-ab3f-439f-b608-365c56110947)

## Il est aussi possible de modifier le format de la variable directement dans pctremail.

Vous pouvez modifier le format de la variable par défaut {{NAME_VAR}} par un autre format, par exemple [#NAME_VAR#].

Vous devez entrer le nouveau nom du format avec le %s (le code remplacera le %s par le nom de la variable).

Si vous oubliez le %s, il y aura une erreur et celui-ci ne sera pas utilisable, pour notre exemple, on va entrer [#%s#].

### Le code : 

[https://github.com/pctronique/pctremail/blob/main/project/www/example/pctremail/exemple9.php](https://github.com/pctronique/pctremail/blob/main/project/www/example/pctremail/exemple9.php)

![carbon (24)](https://github.com/pctronique/pctremail/assets/101115090/4668fa51-e433-45d4-ad52-02e2ce7212b5)

