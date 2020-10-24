# Mailbadger Roadmap 2020

The purpose of this document is to lay out a plan for our initial MVP of Mailbadger. Here we will establish different topics that we want to work on. Keep in mind that this is a living document, as we execute the plans, we may drop or add certain topics and features.

The MVP version of the product will contain all of the fundamentals needed for a viable e-mail marketing tool, and we aim to publish it in early **January 2021**.

## Basics

* The core feature of mailbadger is sending a campaign, which basically translates to sending a large batch of e-mails to subscribers **at once**. This means that this part of the application is the most important, so for the MVP it must be thoroughly tested and proven to handle a large volume of messages.
* Add service limits on a per user basis depending on the tier.
* User roles with multi-tenancy in mind.
* Ability to schedule campaigns.
* Delete account and remove data.

## Backend

## UX
* New users should be greeted with a short walkthrough on how to use the application and should have a smooth experience with sending their first campaign.
  * The steps of creating the resources is important:
    1. Add SES keys
    2. Import subscribers
    3. Create template
    4. Create groups (segments)
    5. Create & send campaign

  The path to sending that first campaign should be clear to the user.
* Work on responsive design (especially pages which include analytics and reports).

## Installation

* Provide the users an easy way to install and run the application.
* Write a comprehensive guide on how to install the application.

## Billing

* Create simple monthly plans for users, which will involve three tiers:
  * FOSS (self-hosted)
  * Free
  * Paid
  * Premium

The **Paid** and **Premium** tiers will be a _pay as you go_ type, based on the number of subscribers, and will be calculated at the end of the billing cycle and included in the costs for the upcoming month
## Documentation

* Setup docs repository.
* Host documentation on netlify.
* API reference.

## Website

* Logo, colors & tagline.
* Setup site repository.
* Host site on netlify.
* Show pricing options.
* Mailbadger vs. alternatives page.
* Features page.
* Terms of use.
* 