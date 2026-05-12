# Project 2: LWC Flow Launcher

## 🎯 Objective
Build an LWC that launches a Screen Flow with configurable inputs.

## Skills Practiced
- Lightning Flow integration
- Screen Flows
- LWC Flow API
- Flow context passing

## 📋 Step-by-Step Guide

### Step 1: Create a Screen Flow
1. Go to Setup > Flows > New Flow
2. Choose **Screen Flow**
3. Add screen components (e.g., input fields)
4. Add Get Records / Action elements
5. Save and Activate

### Step 2: Create the LWC
```javascript
// flowLauncher.js
import { LightningElement, api } from 'lwc';
import { FlowModal } from 'lightning/flowSupport';

export default class FlowLauncher extends LightningElement {
    @api availableActions = [];

    // Call this to start flow
    startFlow(flowApiName, inputVariables) {
        const flow = this.template.querySelector('lightning-flow');
        if (flow) {
            flow.startFlow(flowApiName, inputVariables);
        }
    }
}
```

```html
<!-- flowLauncher.html -->
<template>
    <lightning-flow 
        flow-api-name={flowApiName}
        onflowfinish={handleFlowFinish}>
    </lightning-flow>
    
    <lightning-button 
        label="Launch Flow" 
        onclick={handleLaunch}>
    </lightning-button>
</template>
```

## 🔗 Resources
- [Flow Builder Documentation](https://help.salesforce.com/apex/HTViewHelp?language=en_us&id=sf:sf_flow_builders.htm)
- [Flow API LWC](https://developer.salesforce.com/docs/component-library/bundle/lightning-flow/documentation)

## ✅ Checklist
- [ ] Screen Flow created
- [ ] Flow launches from LWC
- [ ] Input variables passed
- [ ] Output handled

---

*Priority: 🔴 High | Est. Time: 1-2 hours*