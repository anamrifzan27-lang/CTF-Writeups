# WhoSaid — Business Logic Vulnerability

**Platform:** Yes She Hacks CTF 2026  
**Challenge:** WhoSaid  
**Category:** Web Exploitation  
**Difficulty:** Beginner  
**Points:** 100  
**Status:** Solved

## Challenge Overview

The challenge involved a hotel booking application with different room rates depending on the booking date.

The application offered an early-bird rate of **$260 per night** for bookings made on or before 30 June 2026, while the standard rate was **$380 per night**.

The objective was to identify a weakness in how the application handled booking information.

## Investigation

I started by exploring the booking functionality and inspecting the HTML form using the browser's Developer Tools.

During the inspection, I discovered a hidden input field:

```html
<input type="hidden" name="booked_at" value="2026-11-28">
```

The field contained the booking date and was submitted with the rest of the booking information.

This was interesting because hidden form fields are still client-controlled. Hiding a field does not prevent a user from modifying its value.

## Exploitation

The application appeared to rely on the submitted `booked_at` value when determining the applicable booking rate.

I modified the hidden field through Chrome Developer Tools:

```html
<input type="hidden" name="booked_at" value="2026-06-30">
```

I then submitted the booking again.

By changing the date to fall within the early-bird promotion period, the application applied the discounted rate.

## Vulnerability Identified

**Business Logic Vulnerability — Trusting Client-Controlled Input**

The application trusted a date supplied by the client instead of independently determining and validating the booking date on the server.

This allowed a user to manipulate the booking conditions and obtain a discounted rate.

## Recommended Mitigations

- Calculate booking timestamps on the server.
- Never trust hidden form fields for security-sensitive decisions.
- Validate promotional eligibility using server-side data.
- Ensure pricing calculations are performed and enforced on the backend.

## Key Takeaways

This challenge demonstrated that hidden HTML fields are not secure simply because users cannot see them in the normal interface.

It reinforced the importance of inspecting HTTP requests, understanding client-server interactions, and testing business logic rather than focusing exclusively on conventional technical vulnerabilities.

