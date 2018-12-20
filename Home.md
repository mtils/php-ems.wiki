Welcome to the php-ems wiki!

```php
$config->setTemplateVar('INSTALL_BROADCAST_TEST_LISTENERS', true);
$config->setTemplateVar('MASCHINE_URL', 'http://ipdomains');

Event::on('orm.updated', function ($class, $id) {
    \Log::info("orm.updated: $class #$id");
});

$app->afterResolving(\Ems\Events\RESTBroadcaster::class, function (\Ems\Events\RESTBroadcaster $broadcaster) {
    return;
    static $installed;
    if ($installed) {
        return;
    }
    $broadcaster->onBefore('signalize', function ($receiver, $signal) {
        \Log::info("broadcasting: $signal to: {$receiver->getUrl()}");
    });
    $broadcaster->onAfter('signalize', function ($receiver, $signal, $parameters, $response) {
        \Log::info("broadcasted: $signal to: {$receiver->getUrl()} and got $response");
    });
    $installed = true;
});

$passwords = array(
    array('ip_prod@media.immobilienpool.de/','XXXXXXX'),
    array('immobilienpool@zvthueringen','XXXXXXX'),
    array('api@immobilienpool','XXXXXXX'),
    array('api@ipdomains','XXXXXXX')
);

$config->setTemplateVar('MODEL_PASSWORDS', $passwords);

```