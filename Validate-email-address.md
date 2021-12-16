# Verify Emails by API Lookup With 99.9% Accuracy
**Email Validation API** estimates deliverability rates by detecting invalid mailboxes as well as disposable and fraudulent email addresses, spam traps, and honeypots via our simple to use Email Reputation API. Verify email addresses and identify abusive emails in real-time with a low latency API request.

Add the Email Verification API to your registration and checkout pages to validate email addresses in real-time as users interact with your site or app. Prevent fake accounts, typos, bounces, invalid user data, and other abuse. Batch files can also be processed by uploading a CSV file through the user platform.

# Instantly Improve Deliverability & Sender Scores, Lower Bounce Rates
Routine email list cleaning is a best practice utilized by the largest brands and mailers to ensure healthy deliverability rates. Major email service providers like Gmail.com, Yahoo.com, Hotmail.com, AOL.com, Outlook.com, and other large providers worldwide will block senders with high bounce rates and poor domain or IP address reputation. Cleaning your email lists from spam traps, complainers, and invalid emails will prevent inbox bounces to ensure your mail reaches the inbox and not the spam folder.

# Email Risk Analysis & Reputation Assessment
Analyze email address reputation in real-time with email risk analysis including the email's creation date using an estimate of the email age based on when the email was first discovered by Cymatic. The creation date is often referred to as the "First Seen" date. In addition to detecting disposable email services and parked domains, Cymatic can also identify perfectly valid email addresses that have recently engaged in abusive behavior. Through our honeypot threat network and partner feedback program, Cymatic can identify email addresses which were recently involved with chargebacks, fake account creation, account takeover, SPAM, trial abuse, and high risk behavior.

# Email Validation API Use Cases
- **Low Quality Users** - Identify duplicate user accounts, bogus user information, and fake registrations. Automatically prevent low quality users from hurting your ROI.

- **Chargebacks & Payment Fraud** - Prevent chargebacks, high risk transactions, and all types of ecommerce payment fraud.

- **Lead Generation & User Data Verification** - Ensure data that you are collecting or purchasing is valid, accurate, and fresh using real-time email risk scoring.

- **List Cleaning** - Cleanse your email lists by removing invalid and inactive email addresses to ensure healthy bounce rates. Allow your promotional email to have the best chance of inboxing and reaching your clients.

- **Spam Traps** - Identify spam traps and honeypot email addresses that negatively impact your sender score.

- **Hard Bounces** - Prevent hard bounces by pre-screening email addresses before messaging them.

- **Disposable Email Services** - Easily block disposable email addresses and temporary mail services that allow fraudsters to spawn new emails at any time.

# Access Token
Cymatic's apis are protected through access tokens make sure to have one, if you need to know more click [here](https://github.com/cymaticsecurity/Docs/wiki/Access-Token).

# Request 

## Options
- **email** : the email you wish to check.

- **fast** : When this parameter is enabled our API will not perform an SMTP check with the mail service provider, which greatly increases the API speed. Syntax and DNS checks are still performed on the email address as well as our disposable email detection service. This option is intended for services that require decision making in a time sensitive manner. ``boolean``

- **timeout** : Maximum number of seconds to wait for a reply from a mail service provider. If your implementation requirements do not need an immediate response, we recommend bumping this value to 20. Any results which experience a connection timeout will return the **"timed_out"** variable as true. Default value is 7 seconds. ``integer (1-60)``

- **suggest_domain** : Force analyze if the email address's domain has a typo and should be corrected to a popular mail service. By default, this test is currently only performed when the email is **invalid** or if the **"recent abuse"** status is true. ``boolean``

- **strictness** : Sets how strictly **spam traps and honeypots** are detected by our system, depending on how comfortable you are with identifying emails suspected of being a spam trap. 0 is the lowest level which will only return spam traps with high confidence. Strictness levels above 0 will return increasingly more strict results, with level 2 providing the greatest detection rates.

- **abuse_strictness** : Set the strictness level for machine learning pattern recognition of **abusive email addresses** with the "recent_abuse" data point. Default level of 0 provides good coverage, however if you are filtering account applications and facing advanced fraudsters then we recommend increasing this value to level 1 or 2.

- **format** : Result format, by default is `json`, available options are `json` and `xml`.

## POST
```bash
curl -X POST \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer ${access_token}" \
    -d '{"email":"validated@example.com"}' \
    "https://api.cymatic.io/validate/email"
```

## GET 
```bash
curl -X GET \
    -H "Authorization: Bearer ${access_token}" \
    "https://api.cymatic.io/validate/email?email=validated@example.com"
```

# Respond 

## JSON Success Response Example
```json
{
	"valid": true,
	"timed_out": false,
	"disposable": false,
	"first_name": "Unknown",
	"deliverability": "high",
	"smtp_score": 3,
	"overall_score": 4,
	"catch_all": false,
	"generic": false,
	"common": true,
	"dns_valid": true,
	"honeypot": false,
	"frequent_complainer": false,
	"suspect": false,
	"recent_abuse": false,
	"fraud_score":25,
	"leaked": false,
	"suggested_domain": "N\/A",
	"first_seen": {
		"human": "3 months ago",
		"timestamp": 1568061634,
		"iso": "2019-09-09T16:40:34-04:00"
	},
	"domain_age": {
		"human": "3 months ago",
		"timestamp": 1568061634,
		"iso": "2019-09-09T16:40:34-04:00"
	},
	"success": true,
	"spam_trap_score": "none",
	"sanitized_email": "validated@example.com",
	"request_id": "4JAer3sX6rF3PO"
}
```

## XML Success Response Example
```xml
<result>
	<timed_out>false</timed_out>
	<valid>true</valid>
	<disposable>false</disposable>
	<first_name>Unknown</first_name>
	<deliverability>high</deliverability>
	<smtp_score>3</smtp_score>
	<overall_score>4</overall_score>
	<catch_all>false</catch_all>
	<generic>false</generic>
	<common>true</common>
	<dns_valid>true</dns_valid>
	<honeypot>false</honeypot>
	<frequent_complainer>false</frequent_complainer>
	<suspect>false</suspect>
	<recent_abuse>false</recent_abuse>
	<fraud_score>25</fraud_score>
	<leaked>false</leaked>
	<suggested_domain>N/A</suggested_domain>
	<spam_trap_score>none</spam_trap_score>
	<first_seen>
		<human>3 months ago</human>
		<timestamp>1568061634</timestamp>
		<iso>2019-09-09T16:40:34-04:00</iso>
	</first_seen>	
	<domain_age>
		<human>3 months ago</human>
		<timestamp>1568061634</timestamp>
		<iso>2019-09-09T16:40:34-04:00</iso>
	</domain_age>
	<sanitized_email>validated@example.com</sanitized_email>
	<success>true</success>
	<request_id>4JAer3sX6rF3PT</request_id>
</result>
```

# Response Field Definitions
We return a large amount of information for each lookup so your development team has access to a wealth of data when incorporating each API request into your business logic. We recommend blocking or flagging a user, signup, purchase, or other type of transaction when the API confirms that **"disposable"** is `true`, (**"recent_abuse"** is `true` AND **"fraud_score"** = 100), and/or when **"valid"** is `false`. The **Fraud Score** can also provide useful insights to identify high risk emails and mail providers.

For **email marketing**, we recommend only messaging users with a **"deliverability"** value of **"high"** to ensure a low bounce rate so that your messages do not get filtered into the SPAM folder or completely blocked by mail service providers.

## Analyzing Email Verification Results
Treat email addresses as valid when:

- For Email Marketing & Deliverability Analysis - **"valid"** is `true`, **"disposable"** is `false`, AND **"spam_trap_score"** is NOT `high`
For stricter deliverability also scrub records with "spam_trap_score" as "medium" and for even stricter filtering, scrub emails with "frequent_complainer" as `true`.

- For User Quality Analysis - **"valid"** is `true`, **"disposable"** is `false`, AND **"fraud_score"** is less than `100`
Fraud Scores can also be a good indicator for user quality, where scores 80+ are suspicious and 90+ are risky. To prevent against account takeover and credential stuffing, emails with "leaked" as true indicate user data recently compromised on the dark web. The "First Seen" date is also useful in determining the email's age or creation date.