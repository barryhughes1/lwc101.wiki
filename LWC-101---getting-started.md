# Part 1: LWC 101
## Step 1: Create a new Developer Edition org
A developer org has all the features and licenses you need to get started with Salesforce Identity for Customers and Partners. You can use an existing org, trial org, or sandbox for external identity, but a developer org is a great way to get familiar with the product.

* 1. Go to [https://developer.salesforce.com/signup](https://developer.salesforce.com/signup).
* 1. Enter your contact information.
* 1. Enter a unique username.
* 1. Submit the form, and wait for your welcome email.
* 1. In the welcome email, click the link to set your password.

## Step 2: Lightning Web Components - Quick Start
Use the following linked Trailhead Project to install VS Code and connect to the developer edition org and create first LWC. Add it to the Account Record Home Page.
[https://trailhead.salesforce.com/content/learn/projects/quick-start-lightning-web-components](https://trailhead.salesforce.com/content/learn/projects/quick-start-lightning-web-components)

## Step 3: create an Aura Component 'MobileCard'

COMPONENT
```html
<aura:component implements="force:appHostable,flexipage:availableForAllPageTypes,flexipage:availableForRecordHome,force:hasRecordId,forceCommunity:availableForAllPageTypes,force:lightningQuickAction" access="global" >
   
    <aura:attribute name="showTools" type="Boolean" default="false" />    
    <aura:attribute name="record" type="Object" 
                    description="The record object to be displayed"/>
    <aura:attribute name="simpleRecord" type="Object" 
                    description="A simplified view record object to be displayed"/>
    <aura:attribute name="recordError" type="String" 
                    description="An error message bound to force:recordData"/>
    <force:recordData aura:id="record"
                      layoutType="FULL"
                      recordId="{!v.recordId}"
                      targetError="{!v.recordError}"
                      targetRecord="{!v.record}"
                      targetFields ="{!v.simpleRecord}"
                      recordUpdated="{!c.handleRecordUpdated}"
                      mode="VIEW"/>    
        
    <!-- Display a lightning card with details about the record -->

    <aura:if isTrue="{!v.showTools}">
    <div class="Record Details"> 
        <lightning:card iconName="standard:account" title="{!v.simpleRecord.Name}" >
            <div class="slds-p-horizontal--small">
                
                <div class="c-container">
                    <lightning:layout pullToBoundary="medium">
                        <lightning:layoutItem flexibility="auto" padding="horizontal-medium">
                            <a href="tel:+353876487432" target="_blank">
                                <img src="/resource/iconimages/icon-images/phone.png" />
                            </a>
                        </lightning:layoutItem>
                        <lightning:layoutItem flexibility="auto" padding="horizontal-medium">
                            <a href="{! 'https://www.google.com/maps/dir/?api=1&amp;origin=53.278072,-6.215318&amp;destination=' + v.simpleRecord.Location__Latitude__s + ',' + v.simpleRecord.Location__Longitude__s }" target="_blank">
                                <img src="/resource/iconimages/icon-images/google-maps.png" />
                            </a>
                        </lightning:layoutItem>
                        
                        <lightning:layoutItem flexibility="auto" padding="horizontal-medium">
                            <a href="https://twitter.com/bluewavegroup?ref_src=twsrc%5Etfw" target="_blank">
                                <img src="/resource/iconimages/icon-images/twitter.png" />
                            </a>
                        </lightning:layoutItem>
                    </lightning:layout>
                </div>                
            </div>
        </lightning:card>
    </div>
    </aura:if>
    <!-- Display Lightning Data Service errors, if any -->
    <aura:if isTrue="{!not(empty(v.recordError))}">
        <div class="recordError">
            {!v.recordError}</div>
    </aura:if>    
</aura:component>
```

CONTROLLER (JS)

``` javascript
({
    handleRecordUpdated: function(component, event, helper) {
        var eventParams = event.getParams();
        if(eventParams.changeType === "LOADED") {
           // record is loaded (render other component which needs record data value)
            console.log("Record is loaded successfully.");
            component.set("v.showTools", "true");
        } else if(eventParams.changeType === "CHANGED") {
            // record is changed
        } else if(eventParams.changeType === "REMOVED") {
            // record is deleted
        } else if(eventParams.changeType === "ERROR") {
            // there’s an error while loading, saving, or deleting the record
        }
    }    
})
```

Step 4: Add the Aura Component 'MobileCard' to the Account Home Page

Open an Account record in Lightning Experience and select 'Edit Page' from the Setup menu.

![Edit Page](https://devinthecloud.files.wordpress.com/2019/10/mobile-card-page-builder-0.png)

Drag the 'Mobile Card' component on to the Account Page

![](https://devinthecloud.files.wordpress.com/2019/10/mobile-card-page-builder-1.png)

![](https://devinthecloud.files.wordpress.com/2019/10/mobile-card-page-builder-2.png)

![](https://devinthecloud.files.wordpress.com/2019/10/mobile-card-page-builder-3.png)