Salmon supports easy fetching of custom field values for services and clients (more models to come!)


First, fetch the model instance you want to query
```
$relaventModel = \Grizzlyware\Salmon\WHMCS\Service\Service::findOrFail(1);
$relaventModel = \Grizzlyware\Salmon\WHMCS\User\Client::findOrFail(1);
```

Then to fetch the custom field value for a service or client:

```
// All of the following will return the formatted value of the custom field (ie string or boolean) or NULL if no value has ever been set
$relaventModel->customFieldStore()->control_panel;
$relaventModel->customFieldStore()->controlPanel;
$relaventModel->customFieldStore()->get('Control Panel');
$relaventModel->customFieldStore()->get('control_panel');
$relaventModel->customFieldStore()->get('controlPanel');
```

If you need direct access to the CustomFieldValue model, you can query that from the data store:

```
// Assign the data store to a variable for shorter example code
$customFieldDataStore = $relaventModel->customFieldStore();

// The below methods will return the CustomFieldValue model
$fieldValue = $customFieldDataStore->getCustomFieldValue($customFieldDataStore->getFieldBySlug('control_panel'));
$fieldValue = $customFieldDataStore->getCustomFieldValue($customFieldDataStore->getFieldByName('Control Panel'));

// From which you can then access the value and its other attributes
$fieldValue->value;
$fieldValue->created_at;
$fieldValue->updated_at;
```