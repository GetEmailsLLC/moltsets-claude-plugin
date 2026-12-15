# MoltSets

B2B contact data for go-to-market work. MoltSets lets Claude find the right people and
companies for sales, recruiting and partnership outreach, and returns **work contact
details only**: work email, employer, job title, professional profile and company
firmographics.

## What you can do

- **Find people** by name, job title, seniority, department, company, industry or location.
- **Find companies** by industry, size, revenue or location.
- **Get a verified work email** for a person from their LinkedIn profile URL, or from
  their name and company domain.
- **Look up a professional profile** from a LinkedIn URL: title, headline, skills,
  education, and the employer's firmographics.
- **Identify the company behind a business IP address.**
- **Validate a list of email addresses** before sending.
- **Read a company's public website** for its contact page details.
- **Check your account**: plan, balances and usage.

A search or lookup that finds no person or company is not charged. Work emails are
checked for deliverability.

## What it does not return

MoltSets' contact records in this connector carry no personal e-mail addresses, no personal
or mobile phone numbers, no dates of birth and no home addresses. The connector does not
accept or return hashed or device identifiers, and it does not resolve an anonymous
identifier to a named person.

Reading a company's website returns what the company publishes there, such as its contact
e-mail and its phone line. Addresses at consumer mail providers (Gmail, Yahoo and the like)
are removed from what is returned.

## About the data

**Where the data comes from.** MoltSets' business contact records come from third-party B2B
data providers and integration partners; from public sources, such as company websites and
public professional profiles; and from business contact information contributed by our
customers. MoltSets does not collect it directly from the people listed.

**Our legal basis.** MoltSets (GetEmails, LLC) acts as an independent controller of this
data and relies on legitimate interest: helping businesses find and contact other businesses
in a professional capacity. Where a law requires consent, we rely on consent. Customers
remain responsible for their own lawful use of results. Privacy policy:
https://moltsets.com/privacy-policy/

**How to be removed.** Anyone listed can ask to be removed with the opt-out form at
https://app.retention.com/optout. No MoltSets account is needed. A person who has opted out
is no longer returned by this connector's people and contact tools: not their profile, and
not their contact details. The opt-out list is checked on every request.

## Acceptable use

MoltSets is for business use only: sales, marketing, recruiting and research on professional
contacts and companies. Do not use it to locate or profile a private individual for personal
reasons, or to seek a person's government identifiers, financial data or health data.
Contact people only where you have a lawful basis to do so.

## How it connects

This plugin adds one remote server, `https://mcp.moltsets.com/mcp/claude`. Your requests to
its tools (the names, companies, profile URLs or domains you look up) are sent to that
server over HTTPS and answered from MoltSets' data. Nothing is installed or run on your
computer, and the plugin reads no local files.

## Getting started

Add the connector, sign in with your work email, and ask Claude something like:

- "Find VPs of Marketing at software companies with 200–1,000 employees in Texas."
- "Get the work email for this LinkedIn profile: linkedin.com/in/…"
- "Which companies in the logistics industry near Chicago have more than 500 employees?"

Support: support@moltsets.com
