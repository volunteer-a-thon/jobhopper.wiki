Thanks for joining the volunteer-a-thon! 

Please set up your development environment with the instructions here:
https://github.com/volunteer-a-thon/jobhopper/wiki/Setup

The two tasks we have for this volunteer-a-thon are listed below:
1. Hardening/Security for Django: Add https, put in rate limits for data pulling, and implement login mechanisms to prevent unintended users.
* HTTPS + SSL Certificate (at least how to set it up if infrastructure isn't ready)
* Nginx
* Login sessions/authentication
* Account creation/storing passwords 
* Rate limiting/throttling

More thoughts (to-be-organized): 
```
using Auth0 as an authentication tool and Cloudflare for rate-limiting and helping with SSL would be a good way to go.
Auth0 aggregates different sign on methods. So we would write 1 Django auth provider to do an OAuth flow with them, but users would be presented options to sign in with the popular social accounts and username/password without us having to worry about saving that sensitive info.

Cloudflare gives us rate limiting at the domain level rather the machine level. Doing it at the django level would require doing fast writes from potentially many machines to a shared db.

Cloudflare also allows a slower migration to full HTTPS. You get it out of the box with no server changes. Then you can get it working using a self-signed cert that any dev can generate and setup, and the final one would be with a purchased legit registered cert.

You also get bot protection and other stuff for free that way too.

Both have solid free tiers and pricing is reasonable for anything more. They're also tools that volunteer devs wouldn't need access to to work on things and could be managed by the core team
```

2. Adding point in time and rerunability to the load process: Add CICD actions for testing Django, add backend Django tests, streamline data updates and de-duplications

Related tickets:
* https://github.com/codeforboston/jobhopper/issues/62
* https://github.com/codeforboston/jobhopper/issues/83

