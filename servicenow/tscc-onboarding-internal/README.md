# TSCC - Onboarding (Internal) - ServiceNow Implementation

## Overview
This package contains all configurations needed to implement the "Onboarding (Internal)" catalog item in ServiceNow.

## Catalog Information
- **Catalog Name:** Onboarding (Internal)
- **Category:** Asset Management
- **Access:** Compliance Catalyst Team / Internal IT
- **Assignment Group:** Compliance Catalyst Team
- **Sign-off Owner:** Kalpa De Silva

## Implementation Steps

### 1. Create Catalog Category
- Navigate to: Service Catalog > Catalog Definitions > Maintain Categories
- Create Category: "Asset Management"

### 2. Create Catalog Item
- Navigate to: Service Catalog > Catalog Definitions > Maintain Items
- Create new Catalog Item with the following configuration

### 3. Variables Configuration
Create the following variables on the catalog item:

#### Standard Variables
1. **Requested By** (Reference - User)
   - Type: Reference
   - Reference table: sys_user
   - Mandatory: true
   - Default: `javascript:gs.getUserID()`

2. **Mobile Number** (Single Line Text)
   - Type: Single Line Text
   - Auto-populated via Client Script

3. **Email Id** (Single Line Text)
   - Type: Single Line Text
   - Auto-populated via Client Script

4. **Company** (Reference - Company)
   - Type: Reference
   - Reference table: core_company
   - Auto-populated via Client Script

5. **Asset Ownership** (Drop Down)
   - Type: Select Box
   - Choices:
     - purchased: Purchased
     - rented: Rented
   - Mandatory: true

6. **Quantity** (Number)
   - Type: Number
   - Mandatory: true

7. **Asset Type** (Drop Down)
   - Type: Select Box
   - Choices: (See asset_types.csv for complete list)
   - Mandatory: true

8. **Insufficient Supporting Documents** (Drop Down)
   - Type: Select Box
   - Choices:
     - no: No
     - yes: Yes
   - Mandatory: true

#### Conditional Variables (Purchased Assets Only)
9. **Delivery Note** (File Attachment)
   - Type: File Field
   - Visible if: Asset Ownership = Purchased
   - Accepted formats: ZIP, PDF, PNG, JPEG, JPG

10. **Invoice** (File Attachment)
    - Type: File Field
    - Visible if: Insufficient Supporting Documents = Yes
    - Accepted formats: ZIP, PDF, PNG, JPEG, JPG

11. **Purchase Order** (File Attachment)
    - Type: File Field
    - Visible if: Insufficient Supporting Documents = Yes
    - Accepted formats: ZIP, PDF

#### Common Variables
12. **Onboarding Template** (File Attachment)
    - Type: File Field
    - Accepted formats: All

13. **Additional Details** (Multi-line Text)
    - Type: Multi-line Text

### 4. Approval Workflow
Configure Workflow with two approval stages:

#### L1 - IT Business Lead Approval
- Approver: IT Business Lead (dynamic based on requester)
- Instructions: Verify device availability and supporting documents

#### L2 - Finance FAR Confirmation
- Approver: Finance Team
- Instructions: Verify SBU FAR availability

### 5. Tasks Configuration

#### Task 1 (Conditional)
- **Name:** Add devices to FAR with Finance team
- **Trigger:** If Finance FAR Confirmation = Rejected
- **Assignment Group:** Finance Team
- **Short Description:** Coordinate with SBU Finance to include devices into FAR

#### Task 2
- **Name:** Validate Supporting Documents
- **Assignment Group:** Compliance Catalyst Team
- **Duration:** 1 Day
- **Actions:**
  - Verify serial numbers
  - Cross-check delivery note / invoice
  - Validate PO details

#### Task 3
- **Name:** Onboard Assets
- **Assignment Group:** System
- **Duration:** 1 Day
- **Action:** Create asset records in Asset Management System

#### Task 4
- **Name:** Document Attachment
- **Assignment Group:** System
- **Duration:** 1 Day
- **Action:** Attach all supporting documents

#### Task 5
- **Name:** CI Creation
- **Assignment Group:** System
- **Duration:** 1 Day
- **Action:** Create CI entry in ServiceNow CMDB

### 6. OLA Configuration
Configure SLA Definition with the following conditions:

| Condition | Duration |
|-----------|----------|
| Quantity < 15 | 8 Working Hours |
| Quantity >= 15 AND Quantity < 50 | 16 Working Hours |
| Quantity >= 50 | 32 Working Hours |

## Files Included
- `catalog_item.xml` - Catalog item XML export template
- `variables.xml` - Variable definitions
- `workflow.xml` - Workflow definition
- `client_scripts.js` - Client-side scripts
- `business_rules.js` - Server-side business rules
- `asset_types.csv` - Asset type reference data
- `ola_sla.xml` - SLA definitions

## Installation Instructions
1. Import XML files via Update Set or Application Repository
2. Configure approval groups as per your organization structure
3. Test the catalog item in sub-production environment
4. Deploy to production after UAT sign-off

## Testing Checklist
- [ ] All mandatory fields validated
- [ ] Conditional visibility working correctly
- [ ] Auto-population of user details working
- [ ] Approval workflow triggers correctly
- [ ] All tasks created as expected
- [ ] OLA timers functioning properly
- [ ] File attachment restrictions enforced
