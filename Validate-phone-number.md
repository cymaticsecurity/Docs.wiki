# Global Phone Number Validation and Carrier Lookups
Phone Number Validation API enables quick user verification and chargeback defense on a global scale by analyzing phone numbers to verify their risk score, country of origin, carrier, validity, and line connection status while also detecting fraudulent activity in real time. The phone number lookup API can enrich landline and cellular numbers in over 150 countries.

**Perform carrier lookups by API** in any region to detect disconnected phone numbers and retrieve important carrier info including line types to determine if a number is a VOIP, landline, mobile/wireless, or prepaid line. Reverse phone number lookups can also provide a personal or company name associated with a phone number to help validate identity and prevent abusive behavior.

# Phone Number Validation API Use Cases
- **Reverse Phone Number Lookup** - Search a phone number owner's name with worldwide coverage rates using reverse phone lookups. Easily verify user identity to limit bad actors.

- **Low Quality Users** - Identify duplicate user accounts, stolen user data, and fake registrations. Automatically block low quality accounts.

- **Chargebacks & Payment Fraud** - Mitigate chargebacks, high risk transactions, and all types of ecommerce fraud by detecting phone numbers associated with recent malicious behavior.

- **Instant Validation** - Identify disconnected or inactive phone numbers to quickly validate user data to screen applications, registrations, and payments.

- **Bot Detection** - Filter nonexistent and bogus phone numbers to stop bots, risky users, and bad leads.

- **Geo Filtering** - Filter users by validating their phone number matches their location. Pair with IP Reputation scoring for comprehensive geo filtering.

- **High Risk Behavior** - Analyze user phone numbers to prevent fraudulent numbers by detecting disposable SMS, temporary phone numbers, Google Voice, and VOIPs.

- **Lead Generation & User Data Verification** - Ensure data that you are collecting is valid, accurate, and fresh to prevent fake leads.

# Phone Number Carrier and Line Type Detection API
**Lookup carrier details** and **phone number line types** such as Landline, VOIP, Wireless, Prepaid, etc. with precision accuracy worldwide. Cymatic maintains current data directly from carriers on a global level. Riskier carriers and phone ranges associated with malicious behavior will display elevated Fraud Scores to enable your business logic to effectively identify threats.

# Phone Number Validation API
Accurately **verify phone numbers** worldwide and retrieve a combination of carrier and line type details with risk analysis data to assess phone numbers reputation. Our system collects phone validation and verification data from a wide variety of carriers, with support for all regions. Detect inactive and **disconnected phone numbers** for easy user validation similar to HLR & LRN lookups. The "active_status" will identify if the line is active, the phone is turned off, or if the subscriber is absent or disconnected. Customizable settings allow scoring to be tailored to your audience.

# Reverse Phone Number Lookup API
Lookup the owner of the phone number including first and last name or the company's name with real-time API responses. **Reverse phone lookups** have excellent coverage in the US and Canada and limited support internationally, including Europe and Asia. Reverse name lookups for phone numbers can help verify identity, limit abusive behavior, prevent unwanted callers, and enrich lead and contact details directly through our **reverse phone lookup API**.

# Access Token
Cymatic's apis are protected through access tokens make sure to have one, if you need to know more click [here](https://github.com/cymaticsecurity/Docs/wiki/Access-Token).

# Request 

## Options
- **phone** : Phone number to analyze, Short Phone Number Notice: If the supplied phone number is less than 10 digits and does not have any possible countries included in the API request, then it's likely the phone number will return as invalid. For best results, please ensure phone numbers are at least 10 digits long or supply at least one valid country.

- **strictness** : How in depth (strict) do you want this reputation check to be? Stricter checks may provide a higher false-positive rate. We recommend starting at "0", the lowest strictness setting, and increasing to "1" or "2" depending on your levels of fraud.

- **country** : You can optionally provide us with the default country or countries this phone number is suspected to be associated with. Our system will prefer to use a country on this list for verification or will require a country to be specified in the event the phone number is less than 10 digits.

- **format** : Result format, by default is `json`, available options are `json` and `xml`.


## POST
```bash
curl -X POST \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer ${access_token}" \
    -d '{"phone":"18007132618","country":["US"]}' \
    "https://api.cymatic.io/validate/phone"
```

## GET 
```bash
curl -X GET \
    -H "Authorization: Bearer ${access_token}" \
    "https://api.cymatic.io/validate/phone?phone=18007132618&country[]=US"
```

# Respond 

## JSON Success Response Example
```json
{
	"message": "Phone is valid.",
	"success": true,
	"formatted": "+18007132618",
	"local_format": "(800) 713-2618",
	"valid": true,
	"fraud_score": 44,
	"recent_abuse": false,
	"VOIP": false,
	"prepaid": false,
	"risky": true,
	"active": true,
	"name": "Cymatic",
	"carrier": "Verizon Wireless",
	"line_type": "Toll Free",
	"country": "US",
	"region": "Nevada",
	"city": "Las Vegas",
	"timezone": "America/Los_Angeles",
	"zip_code": "89132",
	"dialing_code": 1,
	"do_not_call": false,
	"leaked": false,
	"active_status": "Active Line",
	"request_id": "4ZGSfWu9RDf3oH"
}
```

## XML Success Response Example

```xml
<result>
	<message>Phone is valid.</message>
	<success>true</success>
	<formatted>+18007132618</formatted>
	<local_format>(800) 713-2618</local_format>
	<valid>true</valid>
	<fraud_score>44</fraud_score>
	<recent_abuse>false</recent_abuse>
	<VOIP>false</VOIP>
	<prepaid>false</prepaid>
	<risky>true</risky>
	<active>true</active>
	<name>Cymatic</name>
	<carrier>Verizon Wireless</carrier>
	<line_type>Toll Free</line_type>
	<country>US</country>
	<region>Nevada</region>
	<city>Las Vegas</city>
	<timezone>America/Los_Angeles</timezone>
	<zip_code>89132</zip_code>
	<dialing_code>1</dialing_code>
	<do_not_call>false</do_not_call>
	<leaked>false</leaked>
	<active_status>Active Line</active_status>
	<request_id>0tt6tE</request_id>
</result>
```

# Response Field Definitions

## Quick Notes
Fraud Scores **>= 75** - `suspicious` - previous reputation issues or low risk proxy/VPN.
Fraud Scores **>= 85** - `high risk` - recent abusive behavior over the past 24-48 hours.
Recent Abuse = **"high"** - indicates frequent abusive behavior over the past 24-48 hours.

## Further Details on Response Results
The Phone Validation API returns many data points so your business logic can make the best decisions for your audience. Analyzing the validity of the phone number and overall **Fraud Score** is usually the best way to determine the overall risk of the user. Risky phone numbers and those with recent abusive behavior are directly indicated in the API results. Fraud Scores **>= 75** are suspicious and are likely to be involved in suspicious or dangerous activities, but not necessarily a fraudulent user. Fraud Scores **>=85** are high risk users that are likely to engage in malicious behavior. Scores in this threshold indicate recent or excessive abuse and fit the profile of a typical risky user.

We recommend blocking or flagging a phone number or transaction as high risk using a combination of the **"fraud_score"**, **"recent_abuse"**, **"VOIP"**, **"prepaid"**, **"active"**, and **"risky"** variables. As every user has their own unique audience, you may find better results only blocking **"invalid"** & **"recent_abuse"** phone numbers or Fraud Scores that are greater than 80-90+.