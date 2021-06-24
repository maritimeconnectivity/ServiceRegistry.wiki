The Service Registry application in written in Java using the Springboot framework.

It currently exposes a number of REST endpoints for creating and managing a list of published G1128-complient service instances.

In terms of the database design, [PostgreSQL](https://www.postgresql.org/) has been chosen alongside the [PostGIS](https://postgis.net/) extension that allows geographical data to be stored and searched upon.

In the previous implementation, the Service Registry also supported G1128 design and service specification but this functionality has been removed to allow for greater flexibility. Now you will only need to provided the MSR links to those specification when declaring an instance.

## Instance Controller
A instance defines any G1128-compliant service that is currently running and allows user to retrieve information about how and where to access it.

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

These operations are based on the old implementation, but the do not necessarily make a lot of sense. Why would we need to provide the name of the instance as an argument and also inside the XML, since they XML value will eventually override the JSON field value?

## XML Controller
Each instance is defined as an XML which is stored on a separate table in the database. 

The XMLs can also be accessed and managed independently of their instance, although this operation should only be allowed for admin users if at all. Since the new Service Registry implementation deals only with instance, there is not much reason for user to play around with the XMLs much.

The XML controller also allows users to validate whether an XML conforms to the G1128 schema standards, as well as access the G1128 schema specifications.
* GET /api/xmls: Allows users to retrieved a list of all current xmls in a paged format
* GET /api/xmls/{id}: Allows users to retrieve information on a single xml based on it's local ID
* POST /api/xmls: Allows users to create new xml and returns the auto-generated ID of the new entry
* PUT /api/xmls/{id}: Allows users to update the information of an existing xml
* DELETE /api/xml/{id}: Allows users to delete an xml
* GET /api/xmls/schemas/{schema}: Allows users to retrieve a G1128 schema specification
* POST api/xmls/validate/{schema}: Allows users to post an XML specification and test whether that conforms to a G1128 schema

## Doc Controller
Each instance can also be described using a simple document (Word/OpenOffice etc.). In a similar way to the XMLs, the Doc controller allows these doc objects to be access and managed independently.

The Doc Controller currently supports the following endpoints:
* GET /api/docs: Allows users to retrieved a list of all current doc in a paged format
* GET /api/docs/{id}: Allows users to retrieve information on a single doc based on it's local ID
* POST /api/docs: Allows users to create new doc and returns the auto-generated ID of the new entry
* PUT /api/docs/{id}: Allows users to update the information of an existing doc
* DELETE /api/docs/{id}: Allows users to delete an doc

## G1128 Schemas
To easily parse and validate the published XMLs, we need access to the G1128 schema specifications. To keep things tidy and allow for even more flexibility the G1128 schema specifications have been added as a separate POM dependency, called **G1128-Schemas**. The source file for this can be found in its own github repository [here](https://github.com/gla-rad/G1128-Schemas).

The G1128-Schema package uses the G1128 XSD schema definitions and auto-gerates the POJOs for them through [JAXB](https://javaee.github.io/jaxb-v2/) (Java Architecture for XML Binding.

This was we can then unmarshall (parse) an XML into its respective java object and then marshall (covert) it back to its XML representation much easier.

During the porting process however, it was noticed that the latest G1128 contains certain errors that do not allow it to be parsed properly. These have been temporarily fixed but we need to inform the appropriate IALA committee to address that issue.

Here is a list of the identified problems:
* ServiceBaseTypesSchema.xsd: The target namespace for this is defined as _ServiceSpecificationSchema.xsd_!
* ServiceInstanceSchema.xsd: The defined namespace _xmlns:xs="http://www.w3.org/2001/XMLSchema"_ is never actually used.
* ServiceInstanceSchema.xsd:The defined namespace _xmlns:ServiceDesignSchema="http://efficiensea2.org/maritime-cloud/service-registry/v1/ServiceDesignSchema.xsd"_ is never actually used.
* ServiceInstanceSchema.xsd: The targetNamespace references the _ServiceDesignSchema.xsd_ instead of the _ServiceInstanceSchema.xsd_.
* ServiceInstanceSchema.xsd: The _<coversAreas>_ is declared with _maxOccurs="unboudned"_ but this is not allowed inside an '<all>' element. To fix this the _maxOccurs_ value was changes to 1 and the _CoverageInfo_ object's _coversArea_ was declared with _maxOccurs="unboudned"_.
* ServiceSpecificationSchema.xsd: The _S100Base:S100_Parameter_ type is not valid.
* ServiceSpecificationSchema.xsd: The reference to the _S100FC:S100_FC_FeatureCatalogue_ type if invalid since this is an element itself... not an element type.