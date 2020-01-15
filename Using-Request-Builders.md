Request Builders are available for some of the more complex or tedious endpoint requests. We'll look at a simpler builder to get an idea of how they work- let's look at the `ConsignmentValidateRequest` helper class.

This helper class helps us build a request array that, when passed through `json_encode`, forms a valid JSON request body expected by the `/consignment/validate` endpoint.

We start by instantiating a new object:

    $request = new UPCC\ConsignmentValidateRequest($deliveryNumber)

The `$deliveryNumber` parameter should be a delivery number that you've either retrieved through the `/consignment/lookup` endpoint or manually through GSX. When the class is instantiated, it checks to make sure the delivery number is in a valid format- if it's not, an error is thrown! While this does not guarantee that the delivery number itself is valid (ie, an existing delivery number in GSX), it does guarantee that you've not formatted it wrong.

After instantiating, we can begin building the request. If you take a look at the documentation for this endpoint, we see that we'll need a delivery number, a GSX Ship-To number, and at least one part. Since we've already got the delivery number, we'll take a look at the GSX Ship-To.

    $request->overrideShipTo($shipTo)

Calling this function is optional. By default, the request will be built (by an instance of `GSXHandler` elsewhere) with the Ship-To of the current user. You only need to manually override the Ship-To if the user has access to multiple child locations and the consignment delivery you are working with is for a different location.

Now, we need to add at least one part. There are two helper functions for this; one each for serialized and unserialized parts. Let's add a serialized part:

    $request->addSerializedPart($partNumber, $serial)

Here, the function will check to make sure that the serial number is in a valid format (again, not that it's a valid serial) and then call the private `addPart(...)` function where additional validation will be performed. To add a serialized part, the following checks will be performed:  
- Is the serial in a valid format?
- Is the part number in a valid format?
- Is the quantity within the bounds accepted by the REST API?

If all checks pass, the serialized part will be added to the request.

Similarly, adding an unserialized part will perform the following checks:
- Is this a unique part number? (Unserialized parts are added as a batch with a quantity > 0)
- Is the part number in a valid format?
- Is the quantity within the bounds accepted by the REST API?

If all checks pass, the serialized part will be added to the request.

Once all the parts have been added, we can build the final array that will form the JSON request body:

    $request->getRequest();

A few final checks are performed:
- Is the delivery number set?
- Has at least one part been added?

If all checks pass, the request body will be returned as an array. We can then use this request body, knowing that it is properly formatted, to actually `POST` to the `/consignment/validate` API via an instance of `GSXHandler`:

    $gsx = new UPCC\GSXHandler($operatorEmail, $shipTo);
    $request = new UPCC\Request\ConsignmentValidateRequest($deliveryNumber);
    [...]
    $response = $gsx->ConsignmentValidate($request->getRequest());
    echo $response->parts[0]->statusDescription
    
    > Device is Active