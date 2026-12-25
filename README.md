# pH7Builder-sensitive-info-disclosure

## Summary

pH7Builder (pH7 Social Dating CMS) through 18.6.0 exposes members' private email addresses to unauthenticated attackers through the public member-browse search. BrowseController::index passes the raw $_GET array into UserCoreModel::search, which treats the mail request parameter as a search filter and appends AND email LIKE :email against the private member email column. When the search returns no rows the controller responds with an HTTP 302 redirect, and when at least one row matches it responds with HTTP 200. This observable 200 versus 302 difference forms a boolean oracle. By requesting user/browse/index?mail=<fragment> with progressively longer substrings, an unauthenticated remote attacker reconstructs the full private email address of every searchable member, character by character, without any account or authorization. The email field is private member data that the public browse feature is not intended to expose or make searchable.

Affected version: pH7Builder v19.3.3

## Disclosure & Acknowledgment

An email reporting this vulnerability was sent to the ph7Builder developers on November 10, 2026, following the project's [Security Policy](https://github.com/pH7Software/pH7-Social-Dating-CMS/security).

However, I have not received any response or acknowledgment of my vulnerability report.

Proof:

![Evidence](evidence/image2.png)

## Walkthrough

The script "email_enum.py" steals members’ private emails through the site’s public search box. That search secretly checks the hidden email field: if any email contains your typed text the page loads normally (200), but if none match it bounces you away (302)

```
┌──(kali㉿kali)-[~/Desktop/CVE-Hunt/ph7]
└─$ python3 email_enum.py localhost 80
```

![Image 1](evidence/image1.png)
