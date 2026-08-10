# Master-Data-Process-Flows

BUSINESS PROCESS DESIGN (BPD)
04.08.01.02 Merchandise & Article Hierarchies
(BPD) 04.08.01.02 Merchandise & Article Hierarchies
BUSINESS PROCESS DESIGN (BPD)
04.08.01.02 Merchandise & Article Hierarchies
Role and Reason for Approval
Role	Reason for Approval
Author	The author is approving to confirm that this document has been prepared in accordance with the programme document management process, that relevant input from any contributory authors has been included and that an appropriate review/editing process has been conducted.
SAP Solution Architect	The SAP Solution Architect is approving, on behalf of solution delivery, to confirm that this Business Process Design document meets the Acceptance Criteria expected of it.
XXX’s Business Process Owner	The XXX’s Business Process Owner is approving on behalf of XXX’s, to confirm that this Business Process Design document has been reviewed by appropriate XXX’s Business stakeholders and that feedback has been incorporated into the document and the document meets the Acceptance Criteria expected of it.
XXX’s Product Manager	The XXX’s Product Manager is approving on behalf of XXX’s, to confirm that this Business Process Design document has been reviewed by appropriate XXX’s Product stakeholders, and that feedback has been incorporated into the document and the document meets the Acceptance Criteria expected of it.
Document Review and Approval
Deliverable reviewers should add a comment over their name listed below to indicate when their review has begun and when their review is complete to support deliverable approvers with visibility of review progress.
Deliverable Tracking ID (SDC-394)
Reviewers	Jemima Holzer	Senior Product Manager
		Moji Forde	Business Change Readiness Lead
		James Gillespie	Head of Supply Chain Transformation
		Deborah Sharman	Head of Supply Chain Transformation
		Matt Warner	Head of Supply Chain - Grocery
		Jon Stone	Head of Finance Transformation
		Steven Long	Head of Finance Transformation
		Andy Hall	Head of Finance Transformation
		Barbara McLaughlin	Director of Finance Transformation
		James Poole	Head of Supply Chain Transformation
		Keith Lucas	
		Hannah Keddie	CCT Senior Architect
		Paul Colin Watts	Business Process Expert - Product Mgt
		Alan Purkayastha	Business Process Expert - Product Mgt
		Brian Shaw	Domain Architect
		Clare Wood	Domain Architect
		Peter Barnes	Group Product Manager
	Approvers	Anusha Paulraj	Business Process Owner - Buy & Source
		Cloe Stout	Head of Product Commercial
		Rob McConkey	Group Product Manager
Note: For each new document approval (e.g. due to a CR, small change etc), the table above should be extended with new rows for the new tracking ID and set of reviewers and approvers.
Version Control
Version	Alteration Reason
V.1 – V.32	Initial drafts
V.33 - V.48	Architecture Feedback Incorporated
V.49	Released for Formal review
V.74	Released for Sign Off 27/Jun/2025
V.75	Approved on 04/Jul/2025
V.76 - V.77	Inclusion of statement in Document Purpose & Scope section (1.2) on current focus of the document being Foods (common statement in all BPDs)
Updated to use common role name ‘Centralised Ops/Admin Team’ throughout. Removed references to ‘Central Data Team’ and 'CDT'.
Note. The version number of the document will be automatically controlled by Confluence (refer to the bottom of the Confluence Page). This table should list the main alteration and approval points with the associated Confluence version number(s) for each.
Table of Contents 
•	BUSINESS PROCESS DESIGN (BPD) 04.08.01.02 Merchandise & Article Hierarchies 
o	1 Document Context, Document Purpose and Scope 
	1.1 Document Context
	1.2 Document Purpose & Scope
	1.3 References
	1.4 Out of Scope of this Document
o	2 Process Group Overview 
	2.1 Process Group Information
	2.2 Policy and Compliance
	2.3 Process Group Design Decisions
o	3 Business Processes 
	3.1 Maintain Article Hierarchy (04.08.01.02.01)
	3.2 Maintain Merchandise Category Hierarchy (04.08.01.02.02)
	3.3 Reclassify Merchandise Category Hierarchy (04.08.01.02.03)
	3.4 Maintain Characteristic and Variant Class (04.08.01.02.04)
o	4 Developments supporting this Process Group 
	4.1 Interfaces
	4.2 Operational Reports
	4.3 Print Forms
	4.4 Enhancements
	4.5 Workflows
o	5 Data Considerations 
	5.1 Data Objects
	5.2 Master Data Design Considerations – Process Group Specific
o	6 Architecture Roadmap Considerations
o	7 Interim Release Addendums
1 Document Context, Document Purpose and Scope
1.1 Document Context
This document is part of the DESIGN Document Set defining the process-oriented solution design of XXX’s Core Commercial Transformation (CCT) Programme.
This document will be stored and maintained in Confluence as part of the Solution Information Assets.
It is a ‘living, breathing document’ that must be maintained throughout the solution lifecycle to maintain the value of this Solution Information Asset. New versions will be published to document changes due to programme change requests, new programmes of work, as well as BAU changes once the solution is live.
 
Note: The current document could be impacted by outstanding design decisions in other BPDs, and this BPD may be impacted by these and require further update following sign-off.
1.2 Document Purpose & Scope
This Business Process Design (BPD) document is used in defining the processes and solution features in scope of the CORE COMMERCIAL TRANSFORMATION PROGRAMME. It details the high-level design and will be supported by separate detailed design solution assets (e.g. detailed functional specifications) during Explore Phase 2. This information is then referenced in the build, testing and application support of the solution.
The current focus is on the design for Food. In the future phases of the programme, this will be broadened to encompass GM, Clothing and Argos as well.
The BPD has sections representing each of the Business Processes within the Process Group; within each section there are sub-sections to capture:
•	Process Diagram (link to latest diagram in Blueworks)
•	Business Process Overview
•	Business Process Variants
•	Process Specific Design Decisions
•	Requirements / User Stories (link to functional requirements in JIRA)
•	Additional Process Specific Design Notes
There are further summary sections on:
•	Developments (summary list of developments supporting this Process Group)
•	Data Considerations
•	Future State Architecture Considerations
Note:
•	The detailed process structure (showing Process Areas, Process Groups, Processes and Steps within the context of the XXX’s Process taxonomy) can be seen in the XXX’s Blueworks system.
•	Process Variants will either be captured as:
a. Annotated paths in the process diagram
b. Separate process diagrams assigned to one process
c. Separate process structure
1.3 References
Documents related to this Business Process Design are shown in the table below:
(Add additional references to the list below that are relevant for this Process Group)
Name	Location	Comments
(GEN) Glossary of SAP Terms	Confluence [LINK]
This document relates to all Process Groups in the XXX’s Process Taxonomy.
(EOSD) Enterprise Organisation Structure Design	Confluence [LINK]
This document relates to all Process Groups
Requirements (User Stories)	JIRA [LINK]
Link to a saved JIRA query that lists approved Requirements (User Stories). 
Hyperlink to Process Group structure
(i.e Level 4 Process)	Blueworks [LINK]
Link to where Level 5 process diagrams can be seen under the Level 4 process. 
 
(BPD) 04.02.02.02 Product Attribute Management	Confluence [LINK]
BPD related to article creation, maintenance and discontinuation processes, where links between article and hierarchies are maintained.
(BPD) 04.08.01.04 Pricing & Promotional Master Data	Confluence [LINK]
BPD related to pricing and promotional master data, where the usage of article hierarchy in pricing is described.
(CRL) 04.08.01.02_Merchandise & Article Hierarchies	Sharepoint [LINK]
Configuration document related to this BPD.
XXXs currently identified list of characteristics and Reference articles. To be confirmed in explore 2
PV1.1.2 Merchandise Category Hierarchy	Confluence [LINK]
Document describes current hierarchies details in XXXs
CCT026 - Article Hierarchy To Be	Sharepoint [LINK]
Document describes - The structure of the Article Hierarchy
C0016 - Phrase into SAP IPD	Confluence [LINK]
The document describes the loading of Phrases into IPD of which one will be the lowest level of the Article Hierarchy
Table 1 References
1.4 Out of Scope of this Document
The items shown in the table below are Out of Scope for this document.
Out of Scope Item	Where is, this Item covered?
Process Roles	Captured in the process diagrams and a separate deliverable will be used as input to the system access role definitions
Technical Design	Separate Technical Design deliverables in the EXPLORE phase can be referenced
Non-Functional requirements (NFR)	The business will capture this information in a separate Non-Functional Requirements document.
Organisational Change & Training Needs	The change impacts captured during the Fit-to-standard Workshops will feed into deliverables that are part of the Change Management Workstream
Listing all the Process Step	This information is available in Blueworks and avoids duplication and dual maintenance costs associated with holding a full process structure in Blueworks and in this document
Process step descriptions	Where a short text description can help the business understanding of the step, or process, this will be maintained direct in Blueworks alongside the process diagram
User procedure for delivering each step in the procedure	This information will form part of the training and user procedure documentation.
Table 2 Out of Scope
2 Process Group Overview
2.1 Process Group Information
The (BPD) 04.08.01.02 Merchandise & Article Hierarchies Process Group covers the end-to-end management of merchandise and article classification structures. This includes the initial setup, ongoing maintenance, and reclassification of the Merchandise Category Hierarchy and the Article Hierarchy.  In addition, the process defines the creation and maintenance of Characteristics, and their assignment to nodes within the Merchandise Category Hierarchy.
Article Hierarchy: 
Organizing Products: The article hierarchy enables business users to group the similar products in user-defined hierarchies in such a way that they are oriented around the customer and the customer's needs. Often used to represent the ‘The Consumer Decision Tree’ (CDT), it reflects how consumers make purchasing decisions.
The following diagram provides an overview of the Article Hierarchy process flow.
 
Merchandise Category Hierarchy
Merchandise categories provide a structured way to organize materials, which in retail is reflected through the Merchandise Category Hierarchy. From a Procurement purchasing perspective, materials can be grouped into merchandise categories and visualized within this hierarchical framework.
The following diagram provides an overview of the Merchandise Category Hierarchy Management process flow.
 
This Process Group includes the following Business Processes:
Business Process 	Comment
Maintain Article Hierarchy (04.08.01.02.01)	Maintain Article Hierarchy process involves the initial setup and ongoing maintenance of the multi-level structure used to group and classify articles. Maintenance activities include adding, modifying, or deactivating hierarchy nodes. While the process primarily leverages standard SAP functionality with minimal customization, it includes one non-standard integration point, which is addressed through a WRICEF. Overall, the process is a high fit to standard SAP.
Maintain Merchandise Category Hierarchy (04.08.01.02.02)	Maintain Merchandise Category Hierarchy process involves setting up and maintaining the Merchandise Category Hierarchy (MCH). It helps group materials from a purchasing view, giving better control and insight into buying strategies. Merchandise categories are arranged in levels, which are organized under higher-level nodes to form a hierarchy.
The main tasks include creating, updating, and deleting merchandise categories and hierarchy nodes. The process mostly uses standard SAP S/4HANA features with little customization.  It includes one migration activity, which is managed through a WRICEF. Overall, the process aligns closely with standard SAP.
Reclassify Merchandise Category Hierarchy (04.08.01.02.03)	This process involves changing the assignment of materials from one merchandise category to another within the Merchandise Category Hierarchy (MCH). Reclassification may be required due to changes in product strategy, assortment structure, or organizational standards. The process uses standard SAP S/4HANA functionality with minimal customization. There are no non-standard integrations in scope, and the process shows a high fit to standard SAP.
Maintain Characteristic and Variant Class (04.08.01.02.04)	This process focuses on creating and maintaining Characteristics and Variant Classes to support detailed material classification within the Merchandise Category Hierarchy (MCH). Characteristics represent specific product attributes, such as flavour, type of food, enabling more granular grouping and analysis. The process is fully supported by standard SAP S/4HANA functionality with no non-standard integrations. Overall, it demonstrates a high fit to standard SAP.
Table 3 Business Processes
Below you can see all Process Groups within the same XXX’s Process Area
04.08.01.02 Merchandise & Article Hierarchies
(see hyperlink in the References sub-section)	04.08.01.02.01 Maintain Article Hierarchy
	04.08.01.02.02 Maintain Merchandise Category Hierarchy
	4.08.01.02.03 Reclassify Merchandise Category Hierarchy
	04.08.01.02.04 Maintain Characteristic and Variant Class
Table 4 All Process Groups in the XXX’s Process Area
Hyperlinks to the latest BPD documents for the other Process Groups are found in the References sub-section.
2.2 Policy and Compliance
As the GS1 hierarchy will be used as a reference point to create the XXXs Merchandise Hierarchy (MCH), follow the process guided by GS1 standards.
Changes to the Merchandise Hierarchy (MCH) must follow defined rules around codification, including when new categories or higher-level structures can be added. Controls must also be in place to manage when and how changes are made.
As the article hierarchy will be reviewed and updated infrequently, all proposed changes should be evaluated, approved, and communicated as part of this structured timeline to ensure smooth integration into the business.
2.3 Process Group Design Decisions
The sub-sections below discuss Process Group level design decisions that impact the Configuration set-up of the solution.
2.3.1. Article Hierarchy
The Article Hierarchy, typically used to group and organize products from a sales perspective, often reflects a Consumer Decision Tree (CDT) and is therefore more detailed than the Merchandise Category Hierarchy (MCH)
•	Trading Hierarchy will be map to SAP Article hierarchy.
•	A client-level Article Hierarchy (AH) will be created to ensure a single, consistent structure is used across the entire company.
•	It has been decided that the hierarchy will consist of 7 levels:
o	Level 1 – Company
o	Level 2 – Business Retail Segment
o	Level 3 – Business Unit Director
o	Level 4 – Category Manager
o	Level 5 – Buyer
o	Level 6 – Sub-Category
o	Level 7 – Segment
•	Note: The Level Label Name may be revised in Explore 2 to ensure a clear distinction between AH and MCH.
AH Levels	AH level Labels Name	Levels Mapping 	AH Example
Level 1	Company	Company	Group
Level 2	Business Retail Segment	Business Unit/Division	Food
Level 3	Business Unit Director	Super Category/Product Group	Perishables
Level 4	Category Manager	Group of Categories	Dairy
Level 5	Buyer	Category	Milk and Milk Substitutes
Level 6	Sub-Category	Sub Category/Class	Milk
Level 7	Segment	SubClass/Sub Section	Flavoured Milk
Table 5 Article Hierarchy Levels
•	Article Hierarchy will be mapped to the Trading hierarchy, currently managed manually and does not exist within legacy systems. The current Trading Hierarchy is driving financial reporting. SAP Article = Trading Hierarchy. 
•	The possibility of updating or replacing the RMS legacy Merchandising Hierarchy to align with the Trading Hierarchy prior to the migration to SAP.
•	The Article Hierarchy will be created at the client level and not per sales area. 1 client - wide Article hierarchy will be defined and activated. Each article will only be assigned to one node of the article hierarchy, i.e. multiple assignments will not be allowed. When Hierarchy is active - Articles will be assigned to end nodes.
•	AH nodes assignment to articles will be mandatory at point of article creation and is covered in Article master BPD.
•	All articles, including Own Brands and Branded Products, must be assigned to a node in the article hierarchy. Linking to the lowest node is required.
•	Change documents can be written for every change in an active article hierarchy. This can be necessary for tracking changes.
•	Article Hierarchy node attributes such as Roles and Responsibilities and Strategies are not required to meet the XXX’s requirements at this time. 
•	The initial setup of the Article Hierarchy will be carried out using a conversion program, covered in (HLD) C0002 Article Hierarchy into SAP S/4HANA. The Article Hierarchy will be initially created as a “Planned” hierarchy. This allows the business to review and validate the target structure in SAP against the source data before activation. The transaction WMATGRP12 can be used to verify the planned hierarchy and identify any inconsistencies. Once validated, the hierarchy can then be activated for operational use.
•	Plan and execute future hierarchy changes in advance, such as seasonal assortment updates or new product launches.
•	The Article Hierarchy will also be uploaded in IPD as Phrases and used for own brand product assignment using conversion C0016.
•	Level 5 (Buyers) will be considered for the MDG, RVCH and Pricing & Promotions workflows. The usage of AH in Pricing & Promotions is described in (BPD) 04.08.01.04 Pricing & Promotional Master Data.
•	The Article Hierarchy will be distributed to the downstream systems. The design for this interface is covered in (HLD) I0001 Article Hierarchy from SAP S/4HANA.
•	Ongoing manual synchronization will be necessary to maintain alignment between the new and legacy structure through the rollout period.This will be a manual task for the downstream systems which are unable to consume the data via interfaces.
 
2.3.2. Article Hierarchy Numbering
•	The Article Hierarchy numbering is designed as an 18-digit code to provide a sufficient numbering range.
•	The numbering of article hierarchy nodes will be managed using an external number range. Since the numbering logic is defined externally and not enforced by the system's internal number range, users are responsible for ensuring that each node is assigned the correct number or digit code. Proper adherence to the defined numbering format is essential for maintaining consistency in the hierarchy.
•	Levels 1 to 3 each have a numbering limit of 99 entries.
•	Levels 4 to 7 each allow up to 999 entries.
•	Each segment of digits corresponds to a specific hierarchy level (e.g., Company, Business Segment, Category, etc.).
•	The numbering is structured sequentially, with each level assigned a fixed number of digits. This allows for easy mapping and traceability from the top-level company down to the individual product segment.
•	The consistent 18-digit format ensures uniformity across all articles and systems.
•	It supports integration and synchronization with legacy and downstream systems.
Below is the numbering logic for reference
Numbering Logic for Food: For the Food business segment, the first four digits starting from Level 2 are fixed as "AH01".
AH Levels	AH Level Labels	Example 1	AH Numbering - Food	Example 2	AH Numbering - Food
Level 1	Company	Group	AH	Group	AH
Level 2	Business Retail Segment	Food	AH0100000000000000	Food	AH0100000000000000
Level 3	Business Unit Director	Perishables	AH0101000000000000	Non-Perishables	AH0102000000000000
Level 4	Category Manager	Dairy	AH0101001000000000	Beverages	AH0102001000000000
Level 5	Buyer	Milk and Milk Substitutes	AH0101001001000000	Soft Drinks	AH0102001001000000
Level 6	Sub-Category	Milk	AH0101001001001000	Carbonated Soft Drinks	AH0102001001001000
Level 7	Segment	Flavoured Milk	AH0101001001001001	Cola Flavored Drinks	AH0102001001001001
Table 6 ArticleHierarchyNumbering_Food
Numbering Logic for GM: For the GM business segment, the first four digits starting from Level 2 are fixed as "AH02"
AH Levels	AH Level Labels	Example 1	AH Numbering - GM	Example 2	AH Numbering - GM
Level 1	Company	Group	AH	Group	AH
Level 2	Business Retail Segment	General Merchandise	AH0200000000000000	General Merchandise	AH0200000000000000
Level 3	Business Unit Director	Home & Living	AH0201000000000000	Electronics	AH0202000000000000
Level 4	Category Manager	Kitchenware	AH0201001000000000	Mobile Devices	AH0202001000000000
Level 5	Buyer	Cookware	AH0201001001000000	Phones & Accessories	AH0202001001000000
Level 6	Sub-Category	Frying Pans	AH0201001001001000	SIM Cards	AH0202001001001000
Level 7	Segment	Non-stick Frying Pans	AH0201001001001001	Prepaid SIM Cards	AH0202001001001001
Table 7 ArticleHierarchyNumbering_GM
Numbering Logic for Clothing: For the Clothing business segment, the first four digits starting from Level 2 are fixed as "AH03"
AH Levels	AH Level Labels	Example 1	AH Numbering - Clothing	Example 2	AH Numbering - Clothing
Level 1	Company	Group	AH	Group	AH
Level 2	Business Retail Segment	Clothing	AH0300000000000000	Clothing	AH0300000000000000
Level 3	Business Unit Director	Men’s Wear	AH0301000000000000	Women’s Wear	AH0302000000000000
Level 4	Category Manager	Shirts	AH0301001000000000	Dresses	AH0302001000000000
Level 5	Buyer	Casual Shirts	AH0301001001000000	Casual Dresses	AH0302001001000000
Level 6	Sub-Category	Cotton Casual Shirts	AH0301001001001000	Maxi Dresses	AH0302001001001000
Level 7	Segment	Short Sleeve Cotton Shirts	AH0301001001001001	Floral Print Maxi Dresses	AH0302001001001001
Table 8 ArticleHierarchyNumbering_Clothing
2.3.3. Merchandise Category Hierarchies
•	XXX’s legacy systems currently do not include an equivalent structure to a Merchandise Category Hierarchy, so a new hierarchy is being developed from the ground up.
•	The Merchandise Category Hierarchy will align with global standards, using the GS1 hierarchy framework as a reference point.
•	Merchandise Category Hierarchy structure is expected to remain static and very limited changes or reclassifications of articles are foreseen by the business.
The MCH will serve as a unified classification model across the entire XXX’s Group, encompassing all product segments including:
o	Food
o	Beverages
o	Health & Beauty Care
o	Clothing
o	Pet Care/Food
o	Non Food Merchandise - Note- During Explore 2, this segment will be revised and updated/expanded to accurately reflect GS1 segment terminology 
•	The Merchandise Category Hierarchy will consist of five levels:
1.	Level 1: Represents the overall company (Group level).
2.	Level 2: Represents major business segments—Food, Beverage, Pet Care/Food, Clothing, Health & Beauty, Non-Food Merchandise
3.	Levels 3 and 4: Will be defined with reference to the GS1 global product classification structure.
4.	Level 5: Represents the detailed Merchandise Category
 
MCH Levels	Level Description	XXXs Level Reference	MCH Example
1	Hierarchy level 1	Company	Group
2	Hierarchy level 2	Business Segment 	Beverages
3	Hierarchy level 3	Family	Alcoholic Beverages
4	Hierarchy level 4	Class	Wine 
5	Merchandise Category	Brick	Red Wine
Table 9 Merchandise Category Hierarchy Levels
The following principles guide the design and implementation of the MCH:
•	Merchandise Category (Lowest node of Merchandise Category Hierarchy) will be used in creation of Article Master.
•	Every product (Article) is assigned to only ONE Merchandise Category (the Lowest Level of hierarchy)
•	 The Merchandise Category Code will:
o	Have a maximum length of 9 digits.
o	Descriptions will follow these constraints:
	Short Description: Maximum of 20 characters; displayed on operational and transactional screens such as Purchase Orders, Sales Orders, and Reporting tools.
	Long Description: Maximum of 50 characters; shown on detailed data views like Material Master and dedicated MCH display screens.
•	Merchandise Hierarchy for reference (first two levels are the same for article hierarchy).
•	Reference articles will be assigned to the appropriate Merchandise Category within the hierarchy.
•	The Merchandise Category Hierarchy (MCH) will be integrated with the Commercial Data Service (CDS) as part of reference data distribution.
The hierarchy will be maintained in SAP, and an outbound interface using SAP's Standard Enterprise Service will be used to send MCH data to CDS. This service supports further distribution to any downstream applications that require the hierarchy information.
•	Merchandise Categories play a critical role across multiple cross-functional workstreams, with the following key use cases:
o	Master Data Governance (MDG):
BRF+ rules are defined at the Merchandise Category (MC) or MCH level to support attribute derivation.
Example: Shelf life values can be derived based on the assigned merchandise category.
o	Reporting:
SAP Standard Operational reporting utilizes the Merchandise Category level as a selection criterion, enabling more targeted and relevant data extraction.
o	Characteristic Assignment:
Characteristics can be assigned to specific merchandise categories or to higher-level nodes in the hierarchy. These attributes are then inherited by all articles assigned to that category or any categories nested beneath it in the hierarchy.
o	Item-level restrictions—such as age-check and quantity purchase limitations—can be managed at the Merchandise Category level to determine which products the rules should apply to at the Point of Sale (POS).
2.3.4 Merchandise Category Hierarchy Numbering (Code - Digit)
Merchandise Category Hierarchy - Code structure (Numbering Convention). The code/number of each MCH level and MC is assigned externally by the business users, the system doesn’t enforce any logic for the number to adhere to the convention outlined below, it is the users responsibility to make sure the numbering follows the agreed principles.
Note: The MCH numbering is currently proposed. The numbering will be validated and may be revised during Explore 2
The proposed numbering convention is outlined below:
MCH Levels	Numbering Convention	Description / Examples	Numbering Limits
MCH Level 1 (Company)	S1 or 1	Represents the top level of the hierarchy – XXX’s as a company
The first digit indicates that this is the top level of the hierarchy.	 
MCH Level 2 (Business Segment)	10	Represents major business segments. The first digit indicates the segment:
•	10= Food
•	20 = Beverages
•	30 = Health & Beauty 
•	40 = Clothing
•	50 =Pet Care/Food
•	60 = Non-Food Merchandise	90 entries possible
MCH Level 3 (Family)	1001	Adds two digits to define the Class within a Family. For example, 201001 = Alcoholic Beverages under the Beverage Family.	99 entries per node
MCH Level 4 (Class)	100101	Next three digits represent withing Class within Family. Grouping of different Class under a Family, Example Alcoholic Beverage under Beverage Family	99 entries per node
Merchandise Category	100101001	Next three digits to define the most granular level – Merchandise Category. For example, 201001001 = Premix Alcohol under Alcoholic Beverages. 3 digit represent Merchandise Category level. This is the lowest level of the hierarchy.	999 entries
Table 10 Merchandise Category Hierarchy Numbering
The diagram below illustrates the numbering convention for Merchandise Category Hierarchy (MCH) nodes that will be used.
 
 
2.3.5. Reclassify Merchandise Category Hierarchy
Merchandise categories are used to classify and structure a company's range of goods for Purchase . SAP merchandise category reclassification is a tool that allows users to change the hierarchy of merchandise categories, as well as the objects assigned to them
Reclassification Function: The reclassification function allows you to change your merchandise category hierarchy, including the objects assigned to the hierarchy (articles and variants).
•	Reclassification of articles
•	Reclassification of Merchandise Category
•	Reclassification of Merchandise Category Hierarchy Nodes
Business scenarios for reclassification:
•	Splitting of oversized merchandise categories or hierarchy levels to improve manageability, with articles or subcategories re-assigned accordingly.
•	Structural changes driven by initiatives such as Efficient Consumer Response (ECR) or the introduction of Category Management, including the addition of new merchandise categories like “Gluten Free.”
•	Articles initially assigned to incorrect merchandise categories during creation.
•	Identification of ‘speciality’ items that require reassignment to more appropriate categories (e.g., premium cheeses moved from Dairy Products to a newly created Specialties category).
XXXs will utilize SAP’s standard reclassification functionality to manage the movement of articles between merchandise categories.
2.3.6. Maintain characteristic and characteristic values
Characteristics play an important part in classification. A characteristic can describe any attribute of Product, an example being the Flavour of a Juice. Characteristics differentiate products and enable you to run a specific search for these objects in the system (for example, you can list all articles with the characteristic value "Mango"
Characteristics processing allows business users to maintain characteristics for merchandise categories, merchandise category hierarchy levels or other objects.
Informative characteristics can be assigned to individual merchandise categories or higher-level hierarchy nodes. When assigned at a hierarchy level, these characteristics will be inherited by all articles linked to that merchandise category, making them available as attributes across relevant articles.
This process covers steps involved in maintenance of characteristics and characteristic values.
The characteristic and characteristic value will be used to define additional XXXs specific attributes that are required for an article.
The Centralised Ops/Administration team will be responsible for maintaining the characteristics.  They will receive a requirement and details from the buying team to maintain the data. The ongoing maintenance of the characteristics will include adding a new characteristic / characteristic value, deleting an existing characteristic.
2.3.7. ·Merchandise Category Reference Articles:
Merchandise Category Reference Articles (commonly referred to as Reference Articles) function as a technical article category, specifically used to support the creation and maintenance of articles within merchandise categories.
•	Template Functionality:
Reference Articles act as templates during the article creation process. They automatically pre-fill a wide range of fields based on predefined business rules. While these values serve as recommended defaults, users retain the flexibility to override them as needed.
•	Site-Specific Views:
Upon creation, the Logistics Distribution Centre (DC) and Store views (article/location data) for Reference Articles are generated and populated for designated reference sites.
While Merchandise Category (MC) Reference Articles will be used to default values during article creation, many of the key rules, validations, and field derivations will be handled directly through MDG (Master Data Governance).
Additionally, even within a single merchandise category, product attributes—such as the base unit of measure—may vary (e.g., Each vs. Kilogram). Given these variations and the role of MDG, it has been decided to create a limited number of MC reference articles. Each reference article will be linked to multiple merchandise categories where appropriate.
An initial list of proposed reference articles is available in the (CRL) 04.08.01.02_Merchandise & Article Hierarchies (linked in the references section: [LINK]). As these reference articles are a form of master data, they are expected to evolve over time
3 Business Processes
3.1 Maintain Article Hierarchy (04.08.01.02.01)
3.1.1 Process Diagram
The master Process Diagram is held within the XXX’s Blueworks system ([LINK]). 
The business roles associated with the process are labelled as ‘swimlanes’ in the process diagram.
3.1.2 Business Process Overview
Process Characteristics
Trigger	Initial set up of Article Hierarchy will be done using conversion program. The maintain Article Hierarchy will trigger in SAP S4/HANA when there is request from Buyer or finance team to change Article Hierarchy
Input	Request form completion outside the system
Output	Article Hierarchy will be updated in SAP S4/HANA and will be distributed to downstream systems. To ensure alignment, the AH node must be manually updated in IPD to maintain consistent AH assignment at the article level.
Volumes and Frequency	Change cycle for AH is expected to be every 6 months, however there will always be the need for updates outside of that window.
Volume -->Around 1900 – 2800 segments within the Final AH structure
Roles	Buyer, Finance, Centralised Ops/Administration Team
Table 11 Maintain Article Hierarchy (04.08.01.02.01) Characteristics
The maintain article hierarchy process should be followed whenever there is the need to change the article hierarchy structure. This should be a very infrequent process and it should be managed carefully outside of business hours, due to the potential locking issues at article level that could happen while the changes are performed.
•	The process begins when Buyers (Category Team) or finance team complete a change request form outside the SAP system.
•	The Centralised Ops/Administration Team then reviews the form to validate the requested changes.
•	Once approved, the current Active Hierarchy is copied into a Planned Hierarchy in SAP.
•	All necessary updates are made within the Planned Hierarchy (e.g., adding, removing, or editing nodes).
•	After changes are finalized, the Planned Hierarchy is copied back to the Active Hierarchy.
•	SAP automatically compares the two hierarchies and applies the changes to the Active Hierarchy, including any added, removed, or modified nodes.
•	Level 7 hierarchy nodes will be used also in IPD to assign to articles in the Own Brand scenario. Any creation of new Level 7 nodes, modifications to existing nodes, or deletions must be manually replicated in PLM (the update of the Phrases in IPD) to ensure alignment with S/4HANA. Additionally, product specifications must be updated in IPD as needed to reflect these changes.
•	Changes to the buyer node (level 5) that imply changes in the RVCH workflow setup or price and promotions workflow steps need to be properly reflected in RVCH, PMR and Vistex.
S. No	Process Step	Description / Examples	Manual / Automated Step?
1	Complete Request Form	Buyer or finance team complete a request form  -  detailing the change required to the hierarchy	Manual Non-SAP process step
2	Review request form	Centralised Ops/Administration team reviews the form to check it contains everything that is required, and the request is plausible and/or not already fulfilled with current hierarchy structure	Manual Non-SAP Process step
3	Apply hierarchy changes	Centralised Ops/Administration Team copy the active hierarchy into a planned version, action the changes into the planned version and copy the planned version back into active	SAP S4/HANA Manual process
4	Replicate Data Downstream	Article hierarchy changes get replicated to the SAP S/4 transactional system as well as non-SAP systems. These will be triggered via daily batch job in S4/HANA - transferred and process automatically.	SAP S4/HANA Automated process
5	Manually update the article hierarchy nodes within IPD and reassign articles as necessary	Article hierarchy nodes are updated in IPD to ensure the article hierarchy assignments remain consistent in IPD.	SAP IPD - Manual Process
Table 12 Article Hierarchy Business Process Steps
3.1.3 Business Process Variants
The main process variants for this process are listed below:
Process Variant	Comment
None	
	
	
Table 13 Maintain Article Hierarchy (04.08.01.02.01) Process Variants
3.1.4 Requirements (User Stories)
Requirements (User Stories) relating to this Process are shown in JIRA.
https://XXXs-tech.atlassian.net/issues/?jql=project%20%3D%20%22Core%20Commercial%20Transformation%22%20%20%0AAND%20type%20%3D%20%22Functional%20Requirement%22%0AAND%20component%20%3D%20%224.8.1.2.1%20Maintain%20Article%20Hierarchy%22%0AORDER%20BY%20created%20DESC 
3.1.5 Process Specific Design Decisions
All the design decisions related to this process have been called out in sections 2.3.1 and 2.3.2.
3.2 Maintain Merchandise Category Hierarchy (04.08.01.02.02)
3.2.1 Process Diagram
The master Process Diagram is held within the XXX’s Blueworks system ([LINK])
The business roles associated with the process are labelled as ‘swimlanes’ in the process diagram.
3.2.2 Business Process Overview
Process Characteristics
Trigger	Requests from buyers or buying managers to update the merchandise category hierarchy may arise due to introducing new product types or segments, splitting existing categories or segments, and similar changes.
Input	Completion of the request form is required to initiate any changes to the merchandise category hierarchy.
Output	The merchandise category hierarchy is updated in SAP S/4HANA
Volumes and Frequency	Merchandise category hierarchy nodes: 400 to 700
Merchandise category hierarchy node assignment: 400 to 700
Merchandise category: 800 to 1500
Merchandise category reference article assignment: 800 to 1500
Roles	Buyers, Centralised Ops/Administration Team
Table 14 Maintain Merchandise Category Hierarchy (04.08.01.02.02) Characteristics
The merchandise category hierarchy maintenance process should be followed whenever a change to the hierarchy is required. This includes updates to any level of the hierarchy, down to the lowest level — the merchandise categories.
Such changes are expected to be rare and infrequent, as the hierarchy established at go-live is designed to cover all current business segment.
Following are few Business Scenarios when Merchandise Category Hierarchy is updated
•	Adding a New Merchandise Category
This is the most common change. While it doesn't alter the structure of the hierarchy itself, it involves adding a new Level 5 (the lowest level). This typically occurs when the XXXs begins offering a new product line that requires its own distinct merchandise category.
•	Reassigning a Merchandise Category to a Different /specific category 
A merchandise category or level may need to be moved from one part of the hierarchy to another. For example, specialty products like Vegan or Organic items may need to be reclassified into more appropriate merchandise categories to better reflect their unique attributes.
•	Splitting Merchandise category hierarchy
A merchandise category or merchandise category hierarchy level that is too large and no longer manageable is to be split in two
•	Merging Categories 
If the existing merchandise categories are too detailed or fragmented, they may be merged to improve manageability and support better business decisions. This helps streamline the hierarchy and improve category focus.
Merchandise Category Hierarchy Change Process:
The process begins with the completion of a change request form, which is then submitted to the Centralised Ops/Administration Team for review.
If the request is complete and accurate, the Centralised Ops/Administration Team carries out the required updates. These updates may include:
•	Creating a new hierarchy node and assigning it to a parent node
•	Modifying hierarchy-level attributes (e.g., updating the description)
•	Deleting a specific node
•	Creating or modifying a merchandise category
It is important to note that characteristics can be assigned to both merchandise category hierarchy nodes and merchandise categories. Therefore, any new node creation requires an assessment to determine whether new characteristics need to be assigned or if existing ones are inherited from the parent node.
Additionally, the deletion of hierarchy nodes or merchandise categories automatically triggers a need to reclassify associated articles. Because of the impact on article classification, this should be handled as a separate and carefully managed process.
Maintain Merchandise Category Process steps:
S. No	Process Step	Description / Examples	Manual / Automated Step?
1	Complete Request Form	Category Team completes a request form outlining the required change to the merchandise category hierarchy.	Manual Non-SAP process
2	Review request form	The Centralised Ops/Administration Team reviews the form to ensure all necessary information is provided and that the request is valid and not already covered by the current hierarchy.	Manual Non-SAP Process
3	Apply hierarchy changes	Master Data Team applies the requested changes. These may include
•	Creating a hierarchy level (Step 4a)
•	Changing hierarchy level (Step 4b)
•	Deleting a hierarchy level (Step 4c)
•	Creating a merchandise category (Step 4d)
•	Changing a merchandise category (Step 4e)
•	Deleting a merchandise category (Step 4f)	SAP S4/HANA Manual process
4a	Hierarchy level creation	New levels are created and assigned to the appropriate parent node. Inherited characteristics are reviewed to ensure they are relevant for that level and the underlying merchandise categories.	SAP S4/HANA Manual process
4b	Hierarchy level change	Centralised Ops/Administration Team - Changes may include updating descriptions, modifying characteristic assignments (add/remove), or reassigning child nodes to different parent nodes. Ensure any new mandatory characteristics relevant to the new parent node are added.	SAP S4/HANA Manual process
4c	Hierarchy level deletion	Centralised Ops/Administration Team - Levels are deleted only after confirming there are no dependent assignments (e.g., Merchandise Categories or sub-levels, Articles and documents). If categories are impacted, reclassification may be required. This should be rare.	SAP S4/HANA Manual process 
4d	Merchandise category creation	Centralised Ops/Administration Team - New merchandise categories are created, assigned to a parent node, linked to a reference article, and evaluated for characteristic relevance. Site assignments are also updated.	SAP S4/HANA Manual process
4e	Merchandise category change	Centralised Ops/Administration Team  - Updates may include changing descriptions, modifying characteristics, or updating the reference article. Characteristics should only be removed if they have no values in any articles, or documents. If new characteristics are added, article-level updates may follow.	SAP S4/HANA Manual process
4f	Merchandise category deletion	Centralised Ops/Administration team - Before a merchandise category with assigned articles is deleted, the reclassification process need to be followed to move them to different MCs.	SAP S4/HANA Manual process
Table 15 Merchandise Category Hierarchy Business Process Steps
3.2.3 Business Process Variants
The main process variants for this process are listed below:
Process Variant	Comment
None	
Table 16 Maintain Merchandise Category Hierarchy (04.08.01.02.02) Process Variants
3.2.4 Requirements (User Stories)
Requirements (User Stories) relating to this Process are mastered in JIRA.
https://XXXs-tech.atlassian.net/issues/?jql=project%20%3D%20%22Core%20Commercial%20Transformation%22%0AAND%20type%20%3D%20%22Functional%20Requirement%22%0AAND%20component%20%3D%20%224.8.1.2.2%20Maintain%20Merchandise%20Category%20Hierarchy%22%0AAND%20status%20%3D%20Approved%0AORDER%20BY%20created%20DESC 
3.2.5 Process Specific Design Decisions
All design decisions related to this process have been called out in section 2.3.3
3.3 Reclassify Merchandise Category Hierarchy (04.08.01.02.03)
3.3.1 Process Diagram
The master Process Diagram is held within the XXX’s Blueworks system ([LINK]).
The business roles associated with the process are labelled as ‘swimlanes’ in the process diagram.
3.3.2 Business Process Overview
Process Characteristics
Trigger	Requests from buyers or buying managers to reclassify MCH or Articles due to following use cases: Incorrect assignment to merchandise Category while creating article master. Articles identified as being 'specialties' in a merchandise category should be assigned  to a suitable merchandise category.  Example Vegan, Organic. Reassignment of Merchandise Categories
Input	Completion of the request form is required to initiate any reclassification of Hierarchy Node and Product.
Output	The merchandise category hierarchy is reclassified in SAP S/4HANA
Volumes and Frequency	Merchandise Category Hierarchy reclassification - Low frequency by design: Reclassification is intended to be an infrequent process, ideally occurring only during scheduled hierarchy reviews.
Low to moderate volume
Roles	Buyers, Centralised Ops/Administration Team
Table 17 Reclassify Merchandise Category Hierarchy (04.08.01.02.03) Characteristics
The reclassification process starts with the buyer or buyer managers completing a request form to the Centralised Ops/Administration team for reclassifying articles, merchandise categories or hierarchy nodes. If it’s a reclassification of an article or groups of articles, Centralised Ops/Administration team needs to check if there are any MDG change requests in progress for those articles before actioning the changes. If there aren’t, then standard apps can be used to reclassify a product or mass reclassify a product.
•	The SAP System runs the following checks and conversions during the reclassification process:
o	The characteristics defined in the source must already have been defined in the target too.
o	The characteristic values in the source must be defined in the target in full. 
•	Characteristic alignment is considered:
o	Relevance of Existing Characteristics: When a node moves from one branch of the hierarchy to another, some characteristics assigned to that node may no longer be relevant or applicable in the new location.
o	Requirement for New Characteristics: The new parent node or branch may have mandatory characteristics that the moved node must now inherit or populate to maintain data integrity and meet reporting/operational needs. Ensure any new mandatory characteristics relevant to the new parent node are added
•	Reclassification of Merchandise Category and Hierarchy should be well-planned and controlled, with impact assessment done beforehand.
•	Tools and reports should be in place to track affected articles and ensure data consistency.
•	For Own Brand, Merchandise Category will be modelled in IPD as a “Product Category”, if any articles are reclassified in SAP S/4HANA, they need to be manually changed in IPD to the new Merchandise Category. 
3.3.3 Business Process Variants
The main process variants for this process are listed below:
Process Variant	Comment
None	
Table 18 Reclassify Merchandise Category Hierarchy (04.08.01.02.03) Process Variants
3.3.4 Requirements (User Stories)
Requirements (User Stories) relating to this Process are mastered in JIRA.
https://XXXs-tech.atlassian.net/issues/?jql=project%20%3D%20%22Core%20Commercial%20Transformation%22%0AAND%20type%20%3D%20%22Functional%20Requirement%22%0AAND%20component%20%3D%20%224.8.1.2.3%20Reclassify%20Merchandise%20Category%20Hierarchy%22%0AORDER%20BY%20created%20DESC 
3.3.5 Process Specific Design Decisions
All design decisions related to this process have been called out in section 2.3.5.
3.4 Maintain Characteristic and Variant Class (04.08.01.02.04)
3.4.1 Process Diagram
The master Process Diagram is held within the XXX’s Blueworks system ([LINK]).
The business roles associated with the process are labelled as ‘swimlanes’ in the process diagram.
3.4.2 Business Process Overview
Process Characteristics
Trigger	Request from buyer or buyer manager to create/change characteristics
Input	Completion of request form
Output	Characteristics created/updated in the S4/HANA systems
Volumes and Frequency	Characteristics will be maintained as product attributes and are considered relatively static, as they do not change frequently.
Roles	Buyer, Centralised Ops/Administration Team
Table 19 Maintain Characteristic and Variant Class (04.08.01.02.04) Characteristics
Characteristics will be created manually in SAP landscape (Dev, QA, Pre-Prod, and Prod) during implementation.
If characteristics are removed or need to be moved to a different node, the characteristic values assigned to articles must be updated beforehand. These updated values will then flow downstream again via I0016.
An initial list of proposed characteristics list is available in the (CRL) 04.08.01.02_Merchandise & Article Hierarchies (linked in the references section: [LINK]). Since these characteristics will be maintained as attributes within article master data, they are expected to evolve over time.
S. No	Process Step	Description / Examples	Manual / Automated Step?
1	Complete Request Form	Buyer or buyer managers fill out a request form specifying the required changes to characteristics	Manual Non-SAP process
2	Review request form	The Centralised Ops/Administration Team reviews the form to ensure it includes all necessary details and that the request is valid and not already covered by existing characteristics or custom fields	Manual Non-SAP Process
3	Apply changes	The Centralised Ops/Administration Team processes the approved changes, which may include:
•	Characteristic Creation (Step 4a)
•	Characteristic Update (Step 4b)
•	Characteristic Deletion (Step 4c)	SAP S4/HANA Manual process
4a	Characteristic creation	A new characteristic is created, assigned to the appropriate merchandise category (MC) or hierarchy node, and its values are defined (if not a free-text field).	SAP S4/HANA Manual process
4b	Characteristic change	Characteristic attributes are updated, which may include adding new values (if it's not free-text), updating the description, or reassigning it to a different hierarchy level or MC.	SAP S4/HANA Manual process
4c	Characteristic deletion	A characteristic is deleted only after confirming it has been removed from all assignments to hierarchy nodes, merchandise categories, and articles. No articles should be using it at the time of deletion.	SAP S4/HANA Manual process
Table 20 Characteristic Business Process Steps
Characteristic Change Process Overview:
The process begins with the buyer or buyer manager submitting a completed request form to propose a change related to characteristics.
Review and Assessment
The Centralised Ops/Administration Team reviews the request to determine:
•	Whether the required functionality already exists (e.g., an existing characteristic that just needs a new value added),
•	If a new characteristic is required, or
•	If the request is not appropriate for a characteristic and should be handled differently (e.g., using custom fields, pricing conditions, or standard SAP fields).
The Master Data Functional Lead plays a key role in evaluating the request from a solution-wide perspective and advising on the best path forward.
Types of Approved Changes: If the request is approved, it will fall into one of three categories:
•	Creation of a new characteristic
•	Modification of an existing characteristic
•	Deletion of an existing characteristic
•	Characteristic Types
Free Text: Allows users to enter any value, up to a specified character limit (e.g., 8 characters).
•	Value List (Dropdown): Provides a fixed list of selectable values; users cannot enter values outside this list.
Change Scenarios:
Creation: The Centralised Ops/Administration Team creates the characteristic, defines its attributes and values (if not free text), and assigns it to a merchandise category (MC) or a higher-level node in the hierarchy.
Modification: May involve:
•	Adding new values (for non–free text characteristics)
•	Updating the description
Reassigning the characteristic to a different MC or hierarchy node
→ Before reassignment, it's critical to check that no articles currently using the characteristic are associated with the original node. If such articles exist, the characteristic cannot be moved.
3.4.3 Business Process Variants
The main process variants for this process are listed below:
Process Variant	Comment
None	
Table 21 Maintain Characteristic and Variant Class (04.08.01.02.04) Process Variants
3.4.4 Requirements (User Stories)
Requirements (User Stories) relating to this Process are mastered in JIRA.
https://XXXs-tech.atlassian.net/issues/?jql=project%20%3D%20%22Core%20Commercial%20Transformation%22%0AAND%20type%20%3D%20%22Functional%20Requirement%22%0AAND%20component%20%3D%20%224.8.1.2.4%20Maintain%20Characteristic%20and%20%20Variant%20Class%22%0AORDER%20BY%20created%20DESC 
3.4.5 Process Specific Design Decisions
Characteristic values are inherited from one hierarchy level to the next. The values in the superior hierarchy level can be adopted as they are in the lower level or they can be amended or enhanced, depending on how the characteristics are defined.
Informative Characteristics (Non Variant Forming can be used for holding important attributes which are relevant only for : 
▪ Information
▪ Reporting purposes
In the current release, informative characteristics will be utilized to maintain article attributes necessary for informational and reporting purposes.
Variant-forming characteristics are not included within the scope of Release 1.
4 Developments supporting this Process Group
This section lists the developments that are in scope for this Process Group. This is just a list of the approved developments; the detail solution design of a development will be held in the ‘Functional Specification (FS)’.
4.1 Interfaces
The following interfaces are identified within this Process Group:
ID	Requirement ID	Interface Description	Source System	Target System	Type, 
e.g., delta, full, request-response etc.	Periodicity	Trigger	Process #	High Level Design
I0001	CORE-1445 - Getting issue details... STATUS 	Article Hierarchy from SAP S/4HANA	SAP S/4 HANA	GPDS-Primary Product Hierarchy Service	Full	Daily		04.08.01.02.01	https://XXXs-tech.atlassian.net/wiki/spaces/CCR/pages/790728095/HLD+I0001+Article+Hierarchy+from+SAP+S+4HANA?atlOrigin=eyJpIjoiMzA4ZDhjYWNiOTU0NGEzNzg2YWJmYjEyY2RiOGZhMGMiLCJwIjoiYyJ9

Table 22 Interfaces within Process Group
4.2 Operational Reports
This section is currently purposefully left blank, as the reporting requirements assessment is in progress and is aimed to be finalised as part of the Analytics Approach which is an Explore Phase 1 deliverable. Once finalised a new version of this document will be issued that will include the list of approved reports and a link to the respective document.
ID	Requirement ID	Report Title (short)	Report Description 	Application	Process #	High Level Design
						
Table 23 Reports within Process Group
4.3 Print Forms
The following forms are identified within this Process Group for development:
ID	Requirement ID	Form Title (short)	Form Description 	Application	Process #	High Level Design
No print forms were identified in this Process Group
Table 24 Forms within Process Group
4.4 Enhancements
The following enhancements are identified within this Process Group for development:
ID	Requirement ID	Enhancement Title (short)	Enhancement Description 	Type*	Application	Process #	High Level Design
No enhancements were identified in this Process Group
* Example types: New custom apps or transactions, BADI Enhancement, User Exit, ABAP batch programs etc
Table 25 Enhancements within Process Group
4.5 Workflows
The following Workflows are identified within this Process Group for development:
ID	Requirement ID	Workflow Title (short)	Workflow Description 	Application	Process #	High Level Design
No Workflows were identified in this Process Group
Table 26 Workflow within Process Group
5 Data Considerations
5.1 Data Objects
The following are the main Data Objects for this Process Group; where useful, identify key processes relating to this data & its design (within this Process Group or elsewhere).
Data Object Description	Data Type 
(Master Data; Transactional Data)
Article Hierarchy	Master Data
Merchandise Hierarchy	Master Data
Merchandise Category	Master Data
Characteristic	Master Data
Reference Article	Master Data
Table 27 Process Group Key Data Objects
5.2 Master Data Design Considerations – Process Group Specific
The Process Design Notes (in section 3 of the BPD documents) will hold process design notes to support the solution build. Process Group specific solution design considerations for Master Data objects are shown below:
There are no Process Group specific considerations for the Master Data objects.
6 Architecture Roadmap Considerations
This section of the document is capturing any notes that relate to the future state architecture and processing of the processes within this Process Group within the XXX’s Taxonomy.
This section may not be an exhaustive list of notes in this area but does capture notes that have been discussed with the process teams.
Process Group: Architecture Roadmap Considerations
None
Table 28 Process Group: Architecture Roadmap Considerations
7 Interim Release Addendums
Release	Release Description	Addendum Link (Confluence Page)
1	 	(BPDA) 04.08.01.02 Merchandise & Article Hierarchies - Core Commercial Transformation - Confluence

 	 	 
 	 	 
Table 19 Business Processes 
 
