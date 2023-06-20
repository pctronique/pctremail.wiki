## Pièce jointe

Vous pouvez ajouter une ou plusieurs pièces jointes.

_fichier php 'index.php' : _

`<?php`

`require __DIR__ . "/../src/class/pctremail/EmailSend.php";`

`$emailSend1 = new EmailSend();`

`$emailSend1->setMailTo("to@test.fr", "to");`

`$emailSend1->setMailFrom("from@test.fr", "from");`

`$emailSend1->setObjet("test");`

`$emailSend1->setMessageText("test");`

`$emailSend1->addAttachment("./favicon.ico");`

`$emailSend1->addAttachment("./test.html");`

`$emailSend1->send();`
