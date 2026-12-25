# pH7Builder-sensitive-info-disclosure

## Summary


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
