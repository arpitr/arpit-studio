---
title: "Accelerated Drupal Contribution using — Github copilot."
description: "How iterative GitHub Copilot prompts helped build, debug, and prepare a cookie-aware Drupal Webform popup module for community contribution."
pubDatetime: 2025-07-05T00:00:00Z
author: "Arpit Rastogi"
featured: false
draft: false
tags:
  - drupal
  - github-copilot
  - ai-assisted-development
  - webform
  - open-source
---
---

## Problem Statement:

A frequent requirement I’ve encountered is enabling the marketing team to capture leads before users can access gated content. However, there’s a delicate balance to strike — users shouldn’t feel overwhelmed by intrusive or repetitive pop-ups. The ideal solution should be intelligent enough to remember if a user has already submitted their information, and avoid prompting them again unnecessarily.

<div style="position: relative; padding-bottom: 56.25%; height: 0;"><iframe src="https://www.loom.com/embed/6364e83e49c244f68cbd8718f3e894f7" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe></div>


## Simple Solution:

A practical approach is to display the lead generation form in a pop-up and use client-side cookies to remember if a user has already submitted the form. This lightweight solution avoids the need for user registration, which would introduce unnecessary complexity leading to increased resource consumption, potential performance degradation, cache miss, and added compliance considerations. The trade-off, however, is that cookies are browser-specific. This means that if the same user accesses the content from a different browser or device, they will be prompted to submit the form again.

To build the solution I prompted Github copilot in multiple iterations, somewhat on similar lines:-

### Iteration 1: Basic Boilerplate

**Prompt:**

> As a senior Drupal Developer help me build a generic Drupal module which I can
> contibute back to community. The module should allow site admin to configure
> what webform to show on what content type. Show webform on popup and when user
> submit the form set cookie. Toggle the popup visibility rules based on if cookie
> is not set.

**Result:**

Got the code for the Module which is installable, allows site admin to configure the webform on per content type basis. However the module was buggy where the webform block was not cache context aware, hence the block cache was causing issues with form visibility. Another issue was cookie set and get method were on client side. Cookie set was causing issue with Drupal webform submission.

### Iteration 2: To bug fix and optimise

**Prompt:**

> As a senior developer now fix the module to load the form on popup on runtime
> by creating a controller for custom endpoint exposing webform data which will be consumed
> on client side to show the form once popup is visible. Create a webform handler
> to set session after form submission which will be captured by event subscriber to
> see if form was submitted and which form, based on it set a cookie.

**Result:**

Now the Form loading was dynamic and cookie set, get was working fine. However the block visibility was still having issue.

### Iteration 3: Fix cache issue.

**Prompt:**

> Since block markup was not showing consistenly on all pages. I requested the prompt.
> Made the block cache context aware based on url path.

**Result:**

Webform started showing as expected.

### Iteration 4: Fix coding standards, best practices.

**Prompt:**

> As Team Lead help review the module to ensure Drupal best practices are followed
> in terms of coding standards, secuity, best practices, performance considerations.

**Result:**

Improved inline comments, Suggested to replace static class loading with dependency injection,

### Iteration 5: Build README.md

**Prompt:**

> Now looking at the module create a README.md which shows the module
> structure, create a mermaid flow for user journeys. Add steps to configure
> module.

**Result:**

[Module README.md](https://git.drupalcode.org/project/webform_popup_cookie_aware/-/blob/1.0.x/README.md?ref_type=heads)

I have over simplified the prompts, however it took me some time to get the module to the place where I can contribute.

Here is the link for the contributed module: [Webform Popup Cookie Aware](https://www.drupal.org/project/webform_popup_cookie_aware).

## My Observation:

While coding has increasingly become a commoditized skill, the true differentiators lie in thoughtful planning, seamless execution, and the ability to connect the dots across systems, teams, and user needs. These are the capabilities that drive meaningful outcomes and set high-performing teams apart.
