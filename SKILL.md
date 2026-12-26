---
name: cdp-playbook
description: >-
  Build a free Customer Data Platform (CDP) module on Semantius. Use for
  requests to build a CDP, customer profile, identity resolution or audience
  segmentation system, in any wording. Typical entities: Customer Identifier,
  Customer Profile, Audience, Audience Member, Data Source, Customer Event,
  Event Type, Audience Sync, Destination, Matching Rule, Profile Merge, Field
  Mapping, Profile Attribute, Calculated Attribute, Calculated Attribute
  Value, Sync Run, Event Forwarding Rule, Source Dataset, Order, Order Line,
  Product, Transformation Rule. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# CDP Playbook

Build a Customer Data Platform (CDP) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Customer profiles. Entities: Customer Identifier, Customer Profile. Enums:
  Identifier Type.
- Audiences. Entities: Audience, Audience Member.
- Data source connections. Entities: Data Source. Enums: Source Type.
- Customer event tracking. Entities: Customer Event, Event Type, Data
  Source.
- Audience activation. Entities: Audience Sync, Destination, Audience,
  Audience Member. Enums: Destination Type.

**Common:**

- Identity matching. Entities: Matching Rule, Customer Identifier, Data
  Source, Profile Merge. Enums: Identifier Type.
- Field mapping. Entities: Field Mapping, Data Source, Profile Attribute.
- Calculated attributes. Entities: Calculated Attribute, Calculated
  Attribute Value, Customer Event, Event Type.
- Sync history. Entities: Sync Run, Audience, Audience Sync, Data Source,
  Destination.
- Event forwarding. Entities: Event Forwarding Rule, Customer Event,
  Destination, Event Type. Enums: Destination Type.
- Choosing data from a source. Entities: Source Dataset, Data Source.
- Purchase history. Entities: Order, Order Line, Product.
- Data transformations. Entities: Transformation Rule, Data Source,
  Destination.

**Also available:**

- Consent management. Entities: Consent Purpose, Consent Record. Enums:
  Communication Channel.
- Campaign response tracking. Entities: Campaign, Customer Event, Event
  Type.
- Suppression list. Entities: Suppressed Identifier. Enums: Identifier Type,
  Suppression Reason.
- Tracking plan. Entities: Event Property, Tracking Plan, Data Source, Event
  Type, Tracking Plan Event. Enums: Event Category.
- Customer journeys. Entities: Journey, Journey Enrollment, Journey Step,
  Audience, Destination.
- Company profiles. Entities: Company, Company Contact.
- Source records. Entities: Data Source, Source Profile.
- Predictive scores. Entities: Customer Score, Prediction Model.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Device tracking. Entities: Customer Device.
- Website sessions. Entities: Customer Event, Event Type, Website Session.
- Customer attribute catalog. Entities: Data Category, Profile Attribute.
- Rules for conflicting values. Entities: Data Source, Profile Attribute,
  Survivorship Rule.
- Privacy requests. Entities: Privacy Request.
- Website personalization. Entities: Audience, Audience Member,
  Personalized Experience.
- Consent rules per destination. Entities: Consent Purpose, Consent
  Record, Destination, Destination Consent Rule.
- Customer interests. Entities: Customer Interest, Interest Topic.
- Data quality checks. Entities: Data Quality Issue, Data Quality Rule,
  Data Source.
- Product categories. Entities: Order, Order Line, Product, Product
  Category.
- Subscription topics. Entities: Subscription Topic, Topic Subscription.
- Audience experiments. Entities: Audience, Audience Experiment, Audience
  Member, Experiment Assignment, Experiment Group.
- Audience templates. Entities: Audience, Audience Template.
- Multiple brands. Entities: Audience, Brand, Consent Purpose, Consent
  Record, Data Source.
- Data retention rules. Entities: Data Category, Retention Rule.
- Tracking plan violations. Entities: Customer Event, Data Source, Event
  Property, Event Type, Tracking Plan, Tracking Plan Event, Tracking
  Violation.
- Data use rules. Entities: Data Category, Data Use Rule, Destination,
  Profile Attribute.
- Passing on privacy requests. Entities: Data Source, Destination, Privacy
  Request, Privacy Request Task.
- Audience approval. Entities: Audience, Audience Approval, Audience Sync,
  Destination.
- Audience priorities. Entities: Audience, Audience Member, Audience
  Priority List, Audience Priority List Entry.
- Duplicate review. Entities: Customer Identifier, Match Candidate,
  Matching Rule, Profile Merge.
- Households. Entities: Household, Household Member.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Marketing Automation (Brand, Campaign)
- Advertising Management (Campaign)
- Customer Relationship Management (Campaign, Company)
- E-commerce and Order Management (Brand, Company, Order, Order Line,
  Product, Product Category)
- Customer Service (Brand, Company, Order, Order Line, Product)
- Data Warehouse and Business Intelligence
- Website Personalization
- Cookie Consent Management
- Product and Web Analytics

Similar products: Hightouch, Rokt mParticle, RudderStack, Twilio Segment,
Klaviyo, Tealium, BlueConic, Lytics.

**Notes (modeling facts the build applies):**

- Consent Record names the parent who gave the consent for a child under 13
  (children's privacy law).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `cdp` ("Customer Data Platform") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Device tracking, Website sessions, Customer attribute catalog, Rules for
   conflicting values, Privacy requests and 17 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Identity matching, Field mapping,
   Calculated attributes, Sync history, Event forwarding, Choosing data from
   a source, Purchase history, Data transformations), and apply any feature
   choices already named in the request. Also available features (Consent
   management, Campaign response tracking, Suppression list, Tracking plan,
   Customer journeys, Company profiles, Source records, Predictive scores)
   are included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Customer Data Platform" with slug `cdp`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
