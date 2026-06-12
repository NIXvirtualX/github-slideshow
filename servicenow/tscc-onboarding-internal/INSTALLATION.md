# ServiceNow Implementation Guide - TSCC Onboarding (Internal)

## Quick Start Installation

### Step 1: Create Update Set
1. Navigate to **System Update Sets > Create Update Set**
2. Name: `TSCC-Onboarding-Internal`
3. Make it the current update set

### Step 2: Import XML Files
Import the following XML files in order via **System Update Sets > Import Preview Set**:

1. `catalog_item.xml` - Catalog item definition
2. `variables.xml` - All catalog variables and choices
3. `workflow.xml` - Approval workflow
4. `ola_sla.xml` - SLA/OLA definitions
5. `business_rules.js` - Server-side scripts
6. `client_scripts.js` - Client-side scripts

### Step 3: Configure Groups
Ensure the following groups exist in your instance:
- **Compliance Catalyst Team** (sys_user_group)
- **Finance Team** (sys_user_group)
- **IT Business Lead** (role or group)
- **System** (for automated tasks)

If they don't exist, create them:
```
Navigate to: User Administration > Groups
Create each group with appropriate members
```

### Step 4: Configure Asset Management Category
1. Navigate to **Service Catalog > Catalog Definitions > Maintain Categories**
2. Ensure "Asset Management" category exists
3. Note the sys_id for catalog_item.xml import

### Step 5: Apply Client Scripts
1. Navigate to **Client Scripts > New**
2. Create three client scripts using code from `client_scripts.js`:
   - **Populate User Details** (onChange, requested_by field)
   - **Manage Conditional Fields** (onChange, asset_ownership & insufficient_supporting_documents)
   - **Validate File Attachments** (onSubmit)

### Step 6: Apply Business Rules
1. Navigate to **Business Rules > New**
2. Create business rules using code from `business_rules.js`:
   - **Populate User Details AJAX** (Script Include)
   - **Set Assignment Group** (before insert, sc_req_item)
   - **Create Onboarding Tasks** (after insert, sc_req_item)
   - **Handle FAR Rejection** (after update, sc_req_item)

### Step 7: Configure Workflow
1. Navigate to **Workflow > Workflow Editor**
2. Open "TSCC - Onboarding Approval Workflow"
3. Verify all activities and transitions
4. Publish the workflow

### Step 8: Test the Catalog Item
1. Navigate to **Service Catalog**
2. Find "TSCC - Onboarding (Internal)" under Asset Management
3. Submit a test request with different scenarios:
   - Purchased asset with documents
   - Rented asset
   - Insufficient documents scenario

## Configuration Notes

### File Attachment Restrictions
To enforce file type restrictions:
1. Navigate to **System Properties > System**
2. Configure `glide.upload.file.types` if needed
3. Or use UI Policies with client scripts (already included)

### OLA Schedule
The default schedule (8a5055c9c61122780043563ef53438e3) is standard business hours.
To modify:
1. Navigate to **Schedules > Schedules**
2. Edit or create a new schedule matching your business hours
3. Update the SLA conditions with the new schedule sys_id

### Approval Routing
For IT Business Lead approval:
- Option 1: Add `u_it_business_lead` reference field to sys_user table
- Option 2: Use manager hierarchy
- Option 3: Use a specific role-based approver

Update the workflow variable `approver_field` accordingly.

## Troubleshooting

### Issue: Variables not showing conditionally
**Solution:** Check client script "Manage Conditional Fields" is active and field names match exactly.

### Issue: Tasks not being created
**Solution:** Verify business rule "Create Onboarding Tasks" has correct catalog item sys_id in condition.

### Issue: OLA not starting
**Solution:** Check SLA definition start condition matches your catalog item.

### Issue: Approval not routing correctly
**Solution:** Verify approver exists and has proper roles/groups assigned.

## Post-Deployment Checklist

- [ ] Catalog item visible in Service Portal
- [ ] All variables render correctly
- [ ] Conditional fields show/hide properly
- [ ] Auto-population of user details works
- [ ] File upload validation works
- [ ] L1 approval routes to IT Business Lead
- [ ] L2 approval routes to Finance Team
- [ ] Tasks created after approval
- [ ] Conditional task created on rejection
- [ ] OLA timers functioning
- [ ] Email notifications configured (if required)

## Support

For issues or questions, contact:
- **Sign-off Owner:** Kalpa De Silva
- **Assignment Group:** Compliance Catalyst Team
