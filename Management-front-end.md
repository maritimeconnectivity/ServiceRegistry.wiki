# Overview 
Aim of management front-end is for having a lightweight interface of managing registered service instances.

Two types of user are identified:
* MSR administrator: managing all services, including service status
* service provider: requesting service registration and managing their own registered services

The current implementation is limited to the MSR admin but can be expanded by further requirements.

Main interests of the MSR front-end are listed below:
* listing registered service instances, sortable and searchable
* registration/editing of service instance mainly using G1128-schema-based XML

The interface takes a XML as major format. After the validation of XML from server side the input fields will be filled out for you and get ready to register or edit.

## Dependency
Now it depends on the modified version of [KasperOlesen's JQuery Datatables Editor](https://github.com/KasperOlesen/DataTable-AltEditor).
Adaptation of interface was required in order to take XML input on the left side of the modal.

## Known issues:
* role and permission should be defined and applied to the interface
* data structure of designs and specifications needs to be clearly defined
* partial use of service instance object from API result - should be updated 
* does the registration require a XML as mandatory?
* who can have permission to change service status?
* consistency of attributes in G1128 service instance schema and service instance class

## Future plans:
* paging
* generic searching supporting paging
* instance searching by design/specification
* service coverage area support
* geographical search
* taking XSD for automatically generating input fields
