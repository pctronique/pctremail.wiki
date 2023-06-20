Pour envoyer un simple message.<br /><br />

fichier php 'index.php' : <br />
`<?php<br />
require __DIR__ . "/../src/class/pctremail/EmailSend.php";<br />
<br />
try {<br />
    $emailSend1 = new EmailSend();<br />
    $emailSend1->setMailTo("to@test.fr");<br />
    $emailSend1->setMailFrom("from@test.fr");<br />
    $emailSend1->setObjet("test");<br />
    $emailSend1->setMessageText("test");<br />
    $emailSend1->send();<br />
} catch (Throwable $th) {<br />
    echo $th->getMessage()."<br />";<br />
}`<br /><br />

Vous pouvez aussi entrer le nom de l'expéditeur et(ou) du destinataire.<br /><br />

fichier php 'index.php' : <br />
`<?php<br />
require __DIR__ . "/../src/class/pctremail/EmailSend.php";<br /><br />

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
