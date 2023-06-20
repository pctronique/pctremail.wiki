## Pour envoyer un simple message.

fichier php 'index.php' :  

++++++++++++++++START CODE++++++++++++++++

`

<?php

require "./src/class/pctremail/EmailSend.php";

$emailSend1 = new EmailSend();

$emailSend1->setMailTo("to@test.fr");

$emailSend1->setMailFrom("from@test.fr");

$emailSend1->setObjet("test");

$emailSend1->setMessageText("test");

$emailSend1->send();

`

++++++++++++++++END CODE++++++++++++++++

## Vous pouvez aussi entrer le nom de l'expéditeur et(ou) du destinataire.

fichier php 'index.php' : 

++++++++++++++++START CODE++++++++++++++++

<?php

require "./src/class/pctremail/EmailSend.php";

$emailSend1 = new EmailSend();

$emailSend1->setMailTo("to@test.fr", "to");

$emailSend1->setMailFrom("from@test.fr", "from");

$emailSend1->setObjet("test");

$emailSend1->setMessageText("test");

$emailSend1->send();

++++++++++++++++END CODE++++++++++++++++
