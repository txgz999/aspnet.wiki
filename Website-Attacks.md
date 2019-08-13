### CSRF

Attackers allure our user to submit request to our website unintentionally to cause some damage to the user or to the website.


CSRF (Cross-Site Request Forgery)
* Rob Shapland, [Cross-site request forgery: Lessons from a CSRF attack example](https://www.computerweekly.com/tip/Cross-site-request-forgery-Lessons-from-a-CSRF-attack-example)
* [Cross site request forgery (CSRF) attack](https://www.imperva.com/learn/application-security/csrf-cross-site-request-forgery/)

CSRF
* CSRF attacker allures our users to submit malicious request to our server. The submit form comes from the attacker, but it submits request to our server
* CSRF attacker cannot read or change cookies in our site
* CSRF attacker cannot get data from our site

CSRF Attack Solutions
* Harsha Kavinda, [Synchronizer Token Pattern](https://medium.com/cross-site-request-forgery-csrf/synchronizer-token-pattern-63871b4c83ad): when user logs in, generate a token and set it as a session variable. Then in every form sends to user, add that session variable value in a hidden field in the form. Once receives the form data submitted by user, check if that hidden field value matches the session variable value
* Harsha Kavinda, [Double Submit Cookie Pattern](https://medium.com/cross-site-request-forgery-csrf/double-submit-cookie-pattern-65bb71d80d9f): when user logs in, generate a token and put it in cookie. Then in every form sends to user, add that cookie value in a hidden field in the form. Once receives the form data submitted by user, check if that hidden field value matches the cookie value