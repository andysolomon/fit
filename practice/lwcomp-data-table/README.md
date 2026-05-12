# Project 3: LWComp Data Table (Advanced)

## 🎯 Objective
Build a performant, styled data table using Lightning Web Components with SLDS.

## Skills Practiced
- SLDS styling
- Lazy loading
- Inline editing
- Custom row actions

## 📋 Step-by-Step Guide

### Use SLDS Classes
```html
<!-- Use SLDS for styling -->
<div class="slds-table slds-table_cell-buffer slds-table_bordered">
    <thead>
        <tr class="slds-line-height_reset">
            <th scope="col"><div class="slds-truncate">Name</div></th>
            <!-- more headers -->
        </tr>
    </thead>
    <tbody>
        <template for:each={records} for:item="record">
            <tr key={record.Id}>
                <td><div class="slds-truncate">{record.Name}</div></td>
            </tr>
        </template>
    </tbody>
</div>
```

### Performance Tips
- Use `lazy` property for large datasets
- Implement virtual scrolling if needed

## 🔗 Resources
- [SLDS Data Table](https://www.lightningdesignsystem.com/components/data-table/)
- [LWC Performance](https://developer.salesforce.com/docs/component-library/bundle/lightning-component-library/documentation)

## ✅ Checklist
- [ ] SLDS styling applied
- [ ] Handles 1000+ rows
- [ ] Responsive design
- [ ] Accessibility

---

*Priority: 🟡 Medium | Est. Time: 2-3 hours*