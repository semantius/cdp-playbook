---
name: cdp-playbook
description: >-
  Build a free Customer Data Platform (CDP) module on Semantius. Use for
  requests to build a CDP, customer profile, identity resolution or audience
  segmentation system, in any wording. Typical entities: Customer Profiles,
  Customer Identifiers, Audience Conditions, Audience Members, Audiences, Data
  Sources, Customer Events, Event Types, Audience Syncs, Destinations, Match
  Rules, Profile Merges, Consent Purposes, Consent Records, Field Mappings,
  Profile Attributes, Calculated Attribute Values, Calculated Attributes,
  Privacy Requests, Order Items, Orders, Products, Sync Runs. Agent-first
  system of record: entities, relationships, roles, permissions, rules and
  business logic, from a data model driven by metadata.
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

- Customer profiles. Entities: Customer Profiles, Customer Identifiers.
  Enums: Identifier Type, Lifecycle Stage.
- Audiences. Entities: Audience Conditions, Audience Members, Audiences.
  Enums: Audience Category.
- Data sources. Entities: Data Sources. Enums: Source Type.
- Event collection. Entities: Customer Events, Event Types, Data Sources.
  Enums: Event Category.
- Audience activation. Entities: Audience Syncs, Destinations, Audience
  Members, Audiences. Enums: Destination Type.
- Identity resolution. Entities: Match Rules, Profile Merges, Customer
  Identifiers. Enums: Identifier Type.

**Common:**

- Consent management. Entities: Consent Purposes, Consent Records. Enums:
  Communication Channel.
- Field mappings. Entities: Field Mappings, Data Sources, Destinations,
  Profile Attributes.
- Calculated attributes. Entities: Calculated Attribute Values, Calculated
  Attributes, Customer Events, Event Types.
- Privacy requests. Entities: Privacy Requests. Enums: Privacy Request Type.
- Purchase history. Entities: Order Items, Orders, Products.
- Sync runs. Entities: Sync Runs, Audience Syncs, Data Sources,
  Destinations.

**Also available:**

- Tracking plans. Entities: Event Properties, Tracking Plan Events, Tracking
  Plans, Data Sources, Event Types. Enums: Event Category.
- Profile attributes. Entities: Profile Attributes. Enums: Data Category,
  Data Sensitivity.
- Suppression list. Entities: Suppressions. Enums: Communication Channel,
  Suppression Reason.
- Campaign responses. Entities: Campaign Responses, Campaigns. Enums:
  Communication Channel, Response Type.
- Company accounts. Entities: Companies, Company Contacts.
- Transformation rules. Entities: Transformation Rules, Data Sources.
- Event forwarding. Entities: Event Forwarding Rules, Data Sources,
  Destinations, Event Types.
- Customer journeys. Entities: Journey Participants, Journey Steps,
  Journeys, Audiences, Destinations.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Communication preferences. Entities: Subscription Topics, Topic
  Subscriptions.
- Predictive scores. Entities: Prediction Models, Prediction Scores.
- Data quality checks. Entities: Data Quality Issues, Data Quality Rules,
  Data Sources.
- Privacy request actions. Entities: Data Sources, Destinations, Privacy
  Request Actions, Privacy Requests.
- Data use policies. Entities: Consent Purposes, Data Use Policies,
  Destinations, Profile Attributes.
- Duplicate matches. Entities: Customer Identifiers, Duplicate Matches,
  Match Rules, Profile Merges.
- Retention rules. Entities: Profile Attributes, Retention Rules.
- Source priority rules. Entities: Data Sources, Profile Attributes,
  Source Priority Rules.
- Warehouse queries. Entities: Data Sources, Warehouse Queries.
- Audience experiments. Entities: Audience Members, Audiences, Experiment
  Groups, Experiment Participants, Experiments.
- Failed record handling. Entities: Data Sources, Destinations, Failed
  Records, Sync Runs.
- Labels. Entities: Labels.
- Saved segments. Entities: Audiences, Saved Segment Conditions, Saved
  Segments.
- Audience requests. Entities: Audience Requests, Audiences.
- Audience templates. Entities: Audience Templates, Audiences.
- Brands. Entities: Audiences, Brands, Data Sources.
- Frequency caps. Entities: Audiences, Destinations, Frequency Caps.
- Privacy notices. Entities: Consent Purposes, Consent Records, Privacy
  Notices.
- Product recommendations. Entities: Product Recommendations, Products.
- Audience priority lists. Entities: Audience Priority Lists, Audiences,
  Priority List Entries.
- Households. Entities: Household Members, Households.
- Source records. Entities: Data Sources, Source Records.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Marketing automation (Brands, Campaigns, Companies)
- Customer relationship management (Campaigns, Companies, Products)
- Customer support (Brands, Companies, Order Items, Orders, Products)
- E-commerce and order management (Brands, Order Items, Orders, Products)
- Advertising management (Campaigns)
- Data warehouse and business intelligence (Orders)
- Cookie consent management
- Product and web analytics
- Website Personalization

Similar products: Hightouch, Rokt mParticle, RudderStack, Twilio Segment,
BlueConic, Tealium, Bloomreach, Klaviyo.

**Notes (modeling facts the build applies):**

- Privacy Requests records when a deletion was passed on to the service
  providers and others who received the data (CCPA).
- Profile Attributes records how long the data is kept (CCPA and children's
  privacy law).
- Consent Records records the parent who consented for a child under 13 and
  how the parent was verified (children's privacy law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Scheduled import from business systems (Customer Profiles, Data
  Sources): Load customer records from the CRM, shop or warehouse on a
  schedule.
- Audience delivery to marketing and ad tools (Audience Members, Audience
  Syncs, Destinations): Send audience members and changes to email,
  advertising and sales tools.
- Automatic profile matching (Customer Identifiers, Customer Profiles,
  Match Rules, Profile Merges): Compare incoming identifiers and join
  profiles of the same person without anyone starting it.
- Event collection from websites and apps (Customer Events, Data Sources):
  Receive events from the organization's websites, apps and servers as they
  happen.
- Automatic audience refresh (Audience Members, Audiences): Recalculate
  who belongs to each audience on a schedule or as new data arrives.
- Data warehouse exchange (Customer Events, Customer Profiles): Copy
  events and profiles to the data warehouse and read customer tables from
  it.
- Consent signal import (Consent Records): Take over the choices visitors
  make in the consent banner and the browser opt-out signal.
- Live event forwarding (Customer Events, Destinations): Pass collected
  events on to other tools within seconds.
- Scheduled trait calculation (Calculated Attribute Values): Work out
  calculated traits again on a schedule from new events.
- Prediction calculation (Prediction Models, Prediction Scores): Train
  models on customer history and score every profile again on a schedule.
- Deletion requests to connected tools (Destinations, Privacy Requests):
  Pass a customer's deletion request on to the connected tools that hold the
  data.
- Live profile lookup (Audience Members, Customer Profiles): Give a
  website or app the visitor's traits and audiences within a moment.
- Automatic removal of old profiles (Customer Profiles, Retention Rules):
  Delete profiles and events by itself once they reach the age set for them.
- Profile enrichment from data providers (Customer Profiles): Add details
  such as company size or interests to a profile from an outside data
  provider.
- Contact matching with a data provider (Customer Identifiers): Get more
  identifiers for audience members from a data provider so that ad tools
  recognize more of them.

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
   Communication preferences, Predictive scores, Data quality checks,
   Privacy request actions, Data use policies and 17 more. Just ask if you
   want to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Consent management, Field
   mappings, Calculated attributes, Privacy requests, Purchase history, Sync
   runs), and apply any feature choices already named in the request. Also
   available features (Tracking plans, Profile attributes, Suppression list,
   Campaign responses, Company accounts, Transformation rules, Event
   forwarding, Customer journeys) are included only when the request or
   questionnaire chooses them.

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

   Before that response, write `cdp-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
