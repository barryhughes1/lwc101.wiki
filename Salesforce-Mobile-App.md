# Overview of the New Salesforce Mobile App

From Winter 20 (October 12th, 2019), Salesforce has introduced a new Mobile App. This App will be Opt-in by System Administrators until the next release. 

The Spring 20 release is planned for February 15, 2020 allowing roughly one quarter for any review, development, and testing operations.

The new Mobile App provides a great deal more functionality and features for tailoring UI Experiences to the device you access Salesforce from.

## Declaring Supported Form Factors by App (Top Level)
Moving forward, every time a new Lightning Application is created in Salesforce, we will specify the supported form factors for that application. This subsequently dictates the behavior of the UI for that application including all objects, tabs and pages. This is a major change from the previous mobile framework introducing options like 'Desktop - Only (default option), Phone - Only or both Desktop and Phone.'

![](https://devinthecloud.files.wordpress.com/2019/10/sf-mobile-app-0.png)

TERMINOLOGY DEFINITION: 'Form factor'
A general design term, referring to the size, shape, and other physical specifications





Customize Individual Pages by Form Factor (Detail Level)
Moving forward, every time a new Lightning Page is created in Salesforce, we will specify the form factor. This enables administrators and developers to assign pages based on form factor, meaning we can represent the same record differently between desktop and phone depending on what should be exposed or hidden or in what way components should be arranged. To this end, there are new templates available based on form factor to help guide design. We are able to preview pages in different formats and apply component visibility rules by form factor to create the best experience possible. Below is a screenshot of the Lightning App Builder with the new Form Factor preview picklist (D).

![](https://devinthecloud.files.wordpress.com/2019/10/sf-mobile-app.png)

The preview picklist (D) changes the form factor of the canvas so you can get an idea of how your page will display on different devices. Currently you can toggle between Phone and Tablet. Each template behaves differently when the preview mode changes.

See the full tour of the Lightning App Builder here for definitions from A-G.

During activation of the Lightning Page you will see new options to Select Form Factor and values based on what the top-level Application supports.

![](https://devinthecloud.files.wordpress.com/2019/10/sf-mobile-app2.png)

Impact to existing Pages
Each Lightning Page should be reviewed by the business to determine if there are mobile form factor requirements. All existing custom Lightning Pages now default to 'Desktop' as the only supported form factor.

Impact on Business Analysts
For business analysts, it will be important to consider device demands screen by screen in future requirements. Generally, if an Object is requested to be made available on a mobile, it is best to review the corresponding Lightning Page(s) and determine if they meet user-expectations on mobile or whether a new, separate Page specifically for that form factor is required. 

Impact on Developers
For Developers, the above change means additional development time may be required based on what form factors are requested, Object by Object and Page by Page.

For programmers specifically, moving forward it is best practice to define <supportedFormFactors> for each page type. If you don’t define <supportedFormFactors>, the component supports the form factors that the page type supports. Components on app pages can render on both phone and desktop because the app page supports both phone and desktop however, components on record and Home pages can render only on desktop because these page types support only desktop. Best to ask the business and design the components accordingly rather than falling back on the default behavior.

# ## Configure Your Component for Different Devices
## Aura Components
To designate which device form factors an Aura component supports, use the design:suppportedFormFactors tag set the component’s design file . The design:suppportedFormFactor subtag supports the type attribute. Valid type values are Large (desktop) and Small (phone).

1. Review the [https://releasenotes.docs.salesforce.com/en-us/summer19/release-notes/rn_lc_form_factor_support.htm](https://releasenotes.docs.salesforce.com/en-us/summer19/release-notes/rn_lc_form_factor_support.htm)

2. Ensure the 'Mobile Card' Aura Component supports both desktop and Phone formats by adding a design file to the component with the following markup

```html
<design:component label="Mobile Card">
    <design:supportedFormFactors>
        <design:supportedFormFactor type="Large"/>
        <design:supportedFormFactor type="Small"/>
    </design:supportedFormFactors>
</design:component>
```

3. Check that the Aura component is now available on mobile

## Lightning Web Components
In the <targetConfigs> section of your Lightning web component configuration file, use the supportedFormFactors tag set to declare which form factors the component supports.

1. Review the [https://releasenotes.docs.salesforce.com/en-us/summer19/release-notes/rn_lc_form_factor_support.htm](https://releasenotes.docs.salesforce.com/en-us/summer19/release-notes/rn_lc_form_factor_support.htm)
and [https://developer.salesforce.com/docs/component-library/documentation/lwc/lwc.use_config_form_factors](https://developer.salesforce.com/docs/component-library/documentation/lwc/lwc.use_config_form_factors)

2. Ensure the 'Mobile Card' Aura Component supports both desktop and Phone formats by adding the following markup to the LWCs .js-meta.xml file.

```html
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>42.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>Hello World LWC</masterLabel>
    <description>This is a Hello World Lightning Web Component.</description>
    <targets>
        <target>lightning__RecordPage</target>
        <target>lightning__AppPage</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__RecordPage">
            <property name="prop1" type="String" />
            <supportedFormFactors>
                <supportedFormFactor type="Large" />
            </supportedFormFactors>
        </targetConfig>
        <targetConfig targets="lightning__AppPage">
            <property name="prop2" type="Boolean" />
            <supportedFormFactors>
                <supportedFormFactor type="Small" />
                <supportedFormFactor type="Large" />
            </supportedFormFactors>
    </targetConfigs>
</LightningComponentBundle>
```

3. Check that the Lightning Web Component is now available on mobile.

Visit the Winter 20 Release Notes for more information
Everything That’s New in the Salesforce App
https://releasenotes.docs.salesforce.com/en-us/winter20/release-notes/rn_mobile_feature_overview_table.htm

Get Ready for the New Salesforce Mobile App
https://releasenotes.docs.salesforce.com/en-us/winter20/release-notes/rn_mobile_app_new.htm
