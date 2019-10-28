The final (optional) part of the workshop is to add a more advanced LWC showing a geographical map with markers showing specific locations.

This unit will create a LWC with html, javascript and xml files that will be displayed on the Account Record Page.

Two versions of the LWC will be created - first displaying hard-coded locations in the javscript of places of interest in Dublin City. The second version will access the record ID of the Account and display its location and the location of any Contacts for the Account. Anonymous Block code is provided to display actual locations for an account based in Dublin City.

## Account Locations (version 1)
1. Create LWC called 'AccountLocations' with the following code:

AccountLocations.html
```html
<template>
    <lightning-map map-markers={mapMarkers} zoom-level="14" list-view="visible">
	</lightning-map>
</template>
```

AccountLocations.js
```javascript
import { LightningElement, api } from 'lwc';

export default class AccountLocationsMap2 extends LightningElement {
    
    @api recordId;   // record ID

//  Sample Locations in Dublin City Center
    mapMarkers = [
        {
            location: {
                Street: 'Leinster House, Kildare St, Dublin 2',
                City: 'Dublin',
                Country: 'Ireland'
            },
            title: 'Leinster House',
            description: 'Irish Parliament Building',
            icon: 'standard:account'
        },
        {
            location: {
                Street: 'College Green, Dublin 2',
                City: 'Dublin',
                Country: 'Ireland'
            },

            title: 'Trinity College Dublin',
            description:
                'Trinity College Dublin, the University of Dublin - Home of the Book of Kells',
                icon: 'standard:account'
        },
        {
            location: {
                Street: 'O\'Connell Street Lower, North City, Dublin 1',
                City: 'Dublin',
                PostalCode: 'D02 VW29',
                Country: 'Ireland'
            },

            title: 'An Post, General Post Office',
            description: 'Of 1916 fame',
            icon: 'standard:account'
        }
   ];
}
```

accountLocations.js-meta.xml
```html
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata" fqn="accountLocationsMap2">
    <apiVersion>47.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>Account and Contacts - Location Map</masterLabel>
    <description>This component displays a map of all locations for a given account record and associated contacts.</description>
    <targets>
        <target>lightning__RecordPage</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__RecordPage">
            <supportedFormFactors>
                <supportedFormFactor type="Large" />
                <supportedFormFactor type="Small" />
            </supportedFormFactors>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

2. Add to the Account Record Page - right hand side. On Desktop and Mobile.

![](https://devinthecloud.files.wordpress.com/2019/10/accountmap-1.png)

## Now Add Record Data to the Map displayed for an Account

3. Create an Apex Class ‘accountLocationsMapController’ - this will return locations via a wrapper class.
```java
public class accountLocationsMapController {
    
    @AuraEnabled(cacheable=true)
    public static List<clientLocationObj> getAccountLocations(String recordId){
        List<clientLocationObj> result = new List<clientLocationObj>();
        
        Account customer = [SELECT ID, Name, BillingStreet, BillingCity, BillingState, 
                            (SELECT ID, firstName, lastName, Title, 
                            MailingStreet, MailingCity, MailingState FROM Contacts) 
                            FROM Account
                            WHERE Id = :recordId];
        
        clientLocationObj accountLocation = new clientLocationObj();
        accountLocation.title = customer.Name;
        accountLocation.description = customer.Name;
        accountLocation.icon = 'standard:account';
        accountLocation.location = new location(customer.BillingStreet, customer.BillingCity, customer.BillingState);
        result.add(accountLocation);

        for(Contact c : customer.contacts) {
            clientLocationObj contactLocation = new clientLocationObj();
            contactLocation.title = c.firstName + ' ' + c.lastName;
            contactLocation.description = c.Title;
            contactLocation.location = new location(c.MailingStreet, c.MailingCity, c.MailingState);
            contactLocation.icon = 'standard:contact';
            result.add(contactLocation);
        }
        return result;
    }

    public class clientLocationObj {
        @AuraEnabled
        public String title { get; set; }
        @AuraEnabled
        public String description { get; set; }
        @AuraEnabled
        public String icon { get; set; }
        @AuraEnabled
        public location location { get; set; }
    }
    public class location {
        @AuraEnabled
        public String Street { get; set; }
        @AuraEnabled
        public String City { get; set; }        
        @AuraEnabled
        public String State { get; set; }   

        public location(String StreetParam, String CityParam, String StateParam) {
            this.Street = StreetParam;
            this.City = CityParam;
            this.State = StateParam;
        }     
    }
}
```

4. Update Javascript File - AccountLocations.js - replace all of the code in the javscript file with the following 

```javascript
import { LightningElement, api, track, wire } from 'lwc';
import getAccountLocations from '@salesforce/apex/accountLocationsMapController.getAccountLocations';

export default class AccountLocationsMap2 extends LightningElement {
    
    @api recordId;   // record ID
    @track mapMarkers = [{ location: {} }];
    
    @wire(getAccountLocations, { recordId: '$recordId' }) 
    accountLocations({ data, error }) {
       if (data) {
           console.log(JSON.stringify(data));
           this.mapMarkers = data;
           console.log('this.mapMarkers => ', JSON.stringify(this.mapMarkers));
       } else if (error) {
           console.error('ERROR => ', error);
       }
    }
}
```

5. Run the following Anonymous Apex code to create an Account 'Salesforce'

```java
Account customer = new Account(
    name = 'Salesforce (Sandyford)',
    BillingStreet = 'Level 1, Atrium A, Sandyford Business Park',
    BillingCity = 'Dublin',
    BillingState = ''
);
insert customer;

List<Contact> contactsToInsert = new List<Contact>();
contactsToInsert.add(
    new Contact(
        accountId=customer.id, 
        lastName='Gaffney', 
        firstName='Susan',
        Title='Program Manager', 
        MailingStreet='1 Central Park, Leopardstown Rd', 
        MailingCity='Dublin', 
        MailingState=''
));
contactsToInsert.add(
    new Contact(
        accountId=customer.id, 
        lastName='Jones', 
        firstName='James',
        Title='Senior Consultant', 
        MailingStreet='Beacon Court, Bracken Road, Sandyford Industrial Estate', 
        MailingCity='Dublin', 
        MailingState=''
));
insert contactsToInsert;
```

6. Open the account 'Salesforce (Sandyford)' to view the map of locations.

![](https://devinthecloud.files.wordpress.com/2019/10/accountmap-2.png)

![](https://devinthecloud.files.wordpress.com/2019/10/accountmap-3.png)