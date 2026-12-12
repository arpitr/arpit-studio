---
title: "Marketing Form Integration Approach with Websites(Embed vs Form Handler)"
description: "A practical comparison of embedded marketing forms and native website forms using form handlers, covering security, performance, governance, profiling, integrations, and data loss."
pubDatetime: 2023-02-19T00:00:00Z
author: "Arpit Rastogi"
featured: false
draft: false
tags:
  - marketing
  - integration
  - forms
  - data-security
  - data-loss
---
![Marketing Form Integration Approach](@/assets/images/marketing-form-integration-approach.webp)
One of the common use case is to integrate third party marketing forms with the websites. Marketing forms can vary from simple functions like contact us, download resources to complex features like newsletter subscription.

These forms are essentially important touch points to build user profiles for leads which can be potential business later on.

This post is to discuss possible approaches to integrate and guide when to use what approach.

Essentially there are two approaches to integrate forms

1. **Embed marketing forms via iframe:** Where we build the form in marketing automation tools like Pardot, Eloqua, Marketo etc and embed the form iframe code to the website.
2. **Form submission via form handlers/Form POST:** Where we build form in marketing tool and as well as in website. Do form field mapping in the website and set the website form to POST data to marketing form handler.

Now there is no right or wrong approach, it mostly depends on the use case based on following scenarios:-

## 1. Data Ownership

With different regional data protection laws and compliance it becomes critical to strategize data ownership for user submitted data.

- With embed approach we offload data ownership and security to marketing automation tools but at the same point it becomes critical to ensure marketing tool adhere to data security laws.
- On the other hand with form handler approach, onus is on the website development team to comply with data laws.

## 2. Bot Protection

Forms are one of the vulnerable touch points to receive spams and hence they should include spam protection techniques like captcha, form submission limit.

- With embed approach we can rely on marketing automation tool to enable this. In fact some of the large marketing tools are using specialized algorithms to stop spamming.
- With form handler it can be achieved as well, however it will require development effort to integrate with spam control services like recaptch.

## 3. Duplicate/Invalid Records

User submissions would require vetting to avoid flooding of spam leads.

- Some of the marketing automation tools provide automated vetting of user data. They can filter spam requests which enables business team to focus on potential leads which have higher chances of coverting.
- With form handler it might not be feasible to implement a native solution. It will require to explore third party service which can provide vetting process and development effort to integrate it with the website.

## 4. Team who will manage the forms(add new/update existing)

Often websites would require to add new forms or update existing forms by adding or removing fields.

- With embed approach marketing team can easily add new forms on marketing automation tool and drop the embed code in website. Similarly existing forms can be updated on marketing tool and changes will automatically start reflecting on website. This reduces dependency on development team.
- With form handler approach it depends on form building capability on website. Most of the CMS provide form building capability but the processing of building and managing forms at two different places, mapping of fields and attaching form handler is cumbersome and not editorial friendly workflow, hence it might require developer dependency.

## 5. Form Design

Forms are components like any other site building component and hence would/may require to follow strict brand design guidelines.

- Embed forms manage styling on marketing tool with limited control over styling. Hence with this approach expect to have certain design compromises.
- With form handlers, since forms are natively build in websites they provide full control over styling and look and feel of forms.

## 6. Performance

Performance is critical for any website.

- Embed form is a resource request to third party and hence it will be slightly slow(depending on marketing tool performance). With lazy loading of iframe overall page load performance can be improved, however user may experience small delay in loading of form.
- Form handlers involves native forms, less network calls hence offer better performance.

(Note: The slowness might be too negligible to notice as end user in some cases.)

## 7. Progressive Profiling

When a prospect returns to a form, only form fields that the prospect has not previously completed will be shown. Progressive Profiling can be really helpful in collecting more data from prospects as they continue to engage with you via form submissions — you’re more likely to get a higher form conversion rate because you’re not bombarding the prospect with a long form to complete. Most of the marketing automation tools provide this functionality with there embedded forms whereas achieving it with form handler would require development effort to achieve this functionality.

## 8. Legacy Forms

Website may have legacy forms which might require to support working. In such cases embed approach will not work but with development work new form handler can be added to legacy forms with out disturbing the existing workflow.

## 9. Multiple Integrations

In case form submission requires data flow to various downstream systems along with marketing tool, in that case embed approach would not work and form handler can be added to support multiple integrations.

## 10. Data Loss

Data loss could be because of various reasons which includes data loss because third party system is unavailable or for some reasons end users are not able to submit the data in first place.

- With embed approach it’s possible the forms might not load on certain browsers which have js blocked or using AD blockers or iframe blockers or from third party. There is a mitigation to avoid blocking of forms by various AD blocker or iframe blocker plugins by having a subdomain for marketing automation tool, again most of the marketing tool will support this. Doing this iframe source would be under the same root and hence will not be treated as third party content like AD. However for browsers with js disabled the forms will not work but it’s less likely to have end users with js blocked.
- With form handler approach since forms are all native it reduces chance of data loss however in case if marketing tool is down it can still cause data loss.

Monitoring is important aspect to detect potential data loss. Analytics tool can be help how many users visiting the page vs how many are actually submitting the forms or issues reported by users.

## 11. Time to market

How soon the feature needs to rolled out to market.

- Embed approach would be much faster as it does not require any complex development activity.
- Form handler will require larger development effort and will take longer time to market.

The above functions could be one of the parameters to decide what marketing automation tool to go with, since not all tools will support all these functions.

There is no one answer which approach is better, it depends on the use case. Decision can based on out of the box function vs design vs time to integrate vs possible chance of data loss vs editorial or developer control. In fact it does not need to be one way of integrating since we can go with hybrid approach as well.
