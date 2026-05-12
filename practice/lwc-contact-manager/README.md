# Project 1: LWC Contact Manager

## 🎯 Objective
Build a Lightning Web Component that displays and manages contacts using Apex integration.

## Skills Practiced
- LWC fundamentals
- Apex controller integration
- SOQL queries
- Lightning Data Service (optional)

## 📋 Step-by-Step Guide

### Step 1: Create the Apex Controller
```apex
// ContactManagerController.cls
public with sharing class ContactManagerController {
    @AuraEnabled(cacheable=true)
    public static List<Contact> getContacts() {
        return [
            SELECT Id, Name, Email, Phone, Title, Account.Name
            FROM Contact
            ORDER BY Name
            LIMIT 100
        ];
    }
    
    @AuraEnabled
    public static Contact createContact(Contact contact) {
        insert contact;
        return contact;
    }
}
```

### Step 2: Create the LWC JavaScript
```javascript
// contactManager.js
import { LightningElement, wire } from 'lwc';
import getContacts from '@salesforce/apex/ContactManagerController.getContacts';

export default class ContactManager extends LightningElement {
    contacts = [];
    @wire(getContacts)
    wiredContacts({ error, data }) {
        if (data) {
            this.contacts = data;
        } else if (error) {
            console.error(error);
        }
    }
}
```

### Step 3: Create the LWC HTML
```html
<!-- contactManager.html -->
<template>
    <lightning-card title="Contacts" icon-name="standard:contact">
        <div class="slds-p-around_medium">
            <template if:true={contacts}>
                <lightning-datatable
                    key-field="Id"
                    data={contacts}
                    columns={columns}>
                </lightning-datatable>
            </template>
        </div>
    </lightning-card>
</template>
```

### Step 4: Add Columns Definition
```javascript
// In contactManager.js, add:
columns = [
    { label: 'Name', fieldName: 'Name' },
    { label: 'Email', fieldName: 'Email' },
    { label: 'Phone', fieldName: 'Phone' },
    { label: 'Title', fieldName: 'Title' },
    { label: 'Account', fieldName: 'Account.Name' }
];
```

## 🔗 Resources
- [LWC Documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning-component-library/documentation)
- [LWC Quick Start](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-basics)

## ✅ Checklist
- [ ] Apex controller returns contact list
- [ ] LWC displays contacts in datatable
- [ ] Basic styling applied
- [ ] Deployed to org

---

*Priority: 🔴 High | Est. Time: 1-2 hours*