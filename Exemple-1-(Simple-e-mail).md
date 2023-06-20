## Pour envoyer un simple message.

_fichier php 'index.php' : _  

`<?php

require __DIR__ . "/../src/class/pctremail/EmailSend.php";

try {

    $emailSend1 = new EmailSend();

    $emailSend1->setMailTo("to@test.fr");

    $emailSend1->setMailFrom("from@test.fr");

    $emailSend1->setObjet("test");

    $emailSend1->setMessageText("test");

    $emailSend1->send();

} catch (Throwable $th) {

    echo $th->getMessage()."<br />";

}`

## Vous pouvez aussi entrer le nom de l'expéditeur et(ou) du destinataire.

_fichier php 'index.php' : _ 

`<?php

require __DIR__ . "/../src/class/pctremail/EmailSend.php";

try {

    $emailSend1 = new EmailSend();

    $emailSend1->setMailTo("to@test.fr", "to");

    $emailSend1->setMailFrom("from@test.fr", "from");

    $emailSend1->setObjet("test");

    $emailSend1->setMessageText("test");

    $emailSend1->send();

} catch (Throwable $th) {

    echo $th->getMessage()."<br />";

}`
