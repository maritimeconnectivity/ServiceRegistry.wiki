The Service Registry application in written in Java using the Springboot framework.

It currently exposes a number of REST endpoints for creating and managing a list of published G1128-complient service instances.

In the previous implementation, the Service Registry also supported G1128 design and service specification but this functionality has been removed to allow for greater flexibility. Now you will only need to provided the MSR links to those specification when declaring an instance.

## Instance Controller
A instance defines any G1128-complient service that is currently running and allows user to retrieve information about how and where to access it.

The Instance Controller of the service  exposes the following endpoints:
* GET /api/instances: Allows users to retrieved a list of all current instances in a paged format
* GET /api/instances/{id}: Allows users to retrieve information on a single instance based on it's local ID
* POST /api/instances: Allows users to create new instance and returns the auto-generated ID of the new entry
* PUT /api/instances/{id}: Allows users to update the information of an existing instance
* DELETE /api/instances/{id}: Allows users to delete an instance
* POST /api/instances/{id}/status: Allows users to update the status of the specified instance

The permissions for each of these actions, is currently an open question that we are working on.

In terms of the instance information required for creating an instance, the primary source of truth is a G1128 Instance Specification XML input. This should theoretically contain all the information required for registering an instance.

In practice however, the system will ask a couple of more data field. In a nutshell, here is the JSON object you need to provide for generating an instance:
```xml
{
    "name": "Service Name",
    "version": "X.Y.Z",
    "comment": "Comments",
    "instanceId": "The MRN of the Service",
    "status": "G1128 Service Status",
    "instanceAsXml": {
        "name": "XML Name",
        "comment": "Comments",
        "content": "This is where the G1128 Instance Specification XML goes"
    }
}
```

## XML Controller

## Doc Controller