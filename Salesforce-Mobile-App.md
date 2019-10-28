SALESFORCE MOBILE SETUP (JORGAN)








LWC: https://developer.salesforce.com/docs/component-library/documentation/lwc/lwc.use_config_form_factors

## Lightning Aura Components supporting Form Factors

1. Review the https://releasenotes.docs.salesforce.com/en-us/summer19/release-notes/rn_lc_form_factor_support.htm

2. Ensure the 'Mobile Card' Aura Component supports both desktop and Phone formats

```html
<design:component label="Mobile Card">
    <design:supportedFormFactors>
        <design:supportedFormFactor type="Large"/>
        <design:supportedFormFactor type="Small"/>
    </design:supportedFormFactors>
</design:component>
```

3. Check that the Aura component is now available on mobile


Lightning Web Components supporting Form Factors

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

DEMO: SHOW the LWC and the AURA component on large and small form factors