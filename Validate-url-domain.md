# URL Scanner API for Malicious URLs
**Malicious URL Scanner API** scans links in real-time to detect suspicious URLs. Accurately identify phishing links, malware URLs and viruses, parked domains, and suspicious URLs with real-time risk scores.

**Scan URLs for malware** to detect poor reputation domains, suspicious links, and phishing URLs with a real-time API that can be integrated directly into your site, SOAR, or other third party software. Accurately check URLs for malware without false-positives or missed hit rates. Take URL intelligence a step further with parking domain detection and support to identify domains used for email spam. Easily enhance your SIEM/SOAR platform intelligence with our URL Threat Scanning API. Classify websites with over 70 **website categories** for easier analysis of unknown sites.

# Malicious URL Scanner Use Cases
- **Phishing URL Detection** — Detect malicious URLs used for phishing campaigns and misleading advertising.

- **Malicious URL Scanning** — Identify URLs used for malware and viruses with live threat intelligence feeds that detect zero-day phishing links and suspicious behavior.

- **Parked Domain Detection** — Detect parked domains and easily classify parked domains via API such as ParkingCrew, Sedo, Bodis, Skenzo, ParkLogic, Rook Media, Voodoo, and recognition for all types of parked domains.

- **Filter Email Spammer Domains** — Sift through suspicious emails with detection for domains confirmed as sending email SPAM. Further validate SPAM with real-time email threat scoring.

- **Abusive Domains** - Block emails from disposable email services and throwaway accounts. Pair with IP reputation checks for deeper insight.

# Malicious URL Checker API
Detect malicious sites with live URL scanning via on-demand API requests. Simply call our API from your SOAR, backend, or other third party service to retrieve accurate risk scores. Detect scam sites, phishing, malware, and low reputation domains used for fraudulent behavior. Parked domain detection is also supported. The API only requires a valid URL and will perform over 20 data points in return to summarize the risk level associated with the URL or domain.

# Phishing Detection API
Stop phishing with real-time protection against malicious URLs. Detect zero-day phishing links and newly setup domains, even before other services have had a chance to analyze the URL. Machine learning phishing detection ensures any threat will be accurately classified. Use the "phishing" boolean data point and "risk_score" to identify confirmed phishing links. Additionally, classify domains and URLs into website categories.

# Parked Domain Detection API
Quickly check parked domains and placeholder websites, common patterns for malicious websites and links. Lookup parked domains in real-time to verify if the domain name is currently pointed to a popular parked domain service such as Sedo, ParkingCrew, and many others. Machine learning models also detect private parking domain networks and custom landing pages.

# Access Token
Cymatic's apis are protected through access tokens make sure to have one, if you need to know more click [here](https://github.com/cymaticsecurity/Docs/wiki/Access-Token).

# Request 

## Options
- **url** : the URL to scan.

- **fast** : When enabled, the API will provide quicker response times using lighter checks and analysis. This setting defaults to false.``boolean``

- **strictness** : How strict should we scan this URL? Stricter checks may provide a higher false-positive rate. We recommend defaulting to level "0", the lowest strictness setting, and increasing to "1" or "2" depending on your levels of abuse.

- **format** : Result format, by default is `json`, available options are `json` and `xml`.

## POST
```bash
curl -X POST \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer ${access_token}" \
    -d '{"url":"https://google.com"}' \
    "https://api.cymatic.io/validate/url"
```

## GET 
```bash
curl -X GET \
    -H "Authorization: Bearer ${access_token}" \
    "https://api.cymatic.io/validate/url?url=https%3A%2F%2Fgoogle.com"
```

# Respond 

## JSON Success Response Example
```json
{
	"message": "Success.",
	"success": true,
	"unsafe": false,
	"domain": "google.com",
	"ip_address": "172.217.7.206",
	"server": "nginx",
	"content_type": "text\/html; charset=UTF-8",
	"status_code": 200,
	"page_size": 68553,
	"domain_rank": 1,
	"dns_valid": true,
	"parking": false,
	"spamming": false,
	"malware": false,
	"phishing": false,
	"suspicious": false,
	"adult": false,
	"risk_score": 0,
	"domain_age": {
		"human": "3 months ago",
		"timestamp": 1568061634,
		"iso": "2019-09-09T16:40:34-04:00"
	},
	"category": "Search Engine",
	"request_id": "4ZGSfWu9RDf3oH"
}
```

## XML Success Response Example
```xml
<result>
	<message>Success.</message>
	<success>true</success>
	<unsafe>false</unsafe>
	<domain>google.com</domain>
	<ip_address>172.217.7.206</ip_address>
	<server>nginx</server>
	<content_type>text/html; charset=UTF-8</content_type>
	<status_code>200</status_code>
	<page_size>68553</page_size>
	<domain_rank>1</domain_rank>
	<dns_valid>true</dns_valid>
	<parking>false</parking>
	<spamming>false</spamming>
	<malware>false</malware>
	<phishing>false</phishing>
	<suspicious>false</suspicious>
	<adult>false</adult>
	<risk_score>0</risk_score>
	<domain_age>
		<human>3 months ago</human>
		<timestamp>1568061634</timestamp>
		<iso>2019-09-09T16:40:34-04:00</iso>
	</domain_age>
	<category>Search Engine</category>
	<request_id>0tt6tE</request_id>
</result>
```

# Response Field Definitions

## Quick Notes
- Risk Scores **>= 75** - `suspicious` - usually due to patterns associated with malicious links.

- Suspicious URLs marked with Suspicious = **"true"** will indicate domains with a high chance for being involved in abusive behavior.

- Risk Scores **>= 85** - `high risk` - strong confidence the URL is malicious.

- Risk Scores **= 100** AND Phishing = **"true"** OR Malware = **"true"** - indicates confirmed malware or phishing activity in the past 24-48 hours.

# Further Details on URL Scanning API Results
The **Malicious URL Scanner API** returns many data points so your business logic can make the best decisions for your audience. Analyzing the overall **Risk Score** is usually the best way to determine the overall confidence level. When this value is 100, there is 100% confirmed activity of phishing or malware. Suspicious URLs can be identified with the "suspicious" data point, or by analyzing Risk Scores <= 80. Any URLs above this threshold with scores > 80 are suspicious and likely to be a low reputation URL or domain.

Risk Scores **>=85** have been classified by our deep machine learning as suspected of phishing, malware activity, or similar type of abuse. Risk Scores = 100 will provide confirmation the URL is accurately classified as a malicious link.

We recommend blocking or flagging a URL as malicious using a combination of the **"risk_score"**, **"phishing"**, **"malware"**, **"suspicious"**, **"parking"**, and **"spamming"** variables.

<table>
				<thead>
					<tr>
						<th>Field</th>
						<th>Description</th>
						<th>Possible Values</th>
					</tr>
				</thead>
				<tbody>
					<tr>
						<td>unsafe</td>
						<td>Is this domain suspected of being unsafe due to phishing, malware, spamming, or abusive behavior? View the confidence level by analyzing the "risk_score".</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>domain</td>
						<td>Domain name of the final destination URL of the scanned link, after following all redirects.</td>
						<td>string</td>
					</tr>
					<tr>
						<td>ip_address</td>
						<td>The IP address corresponding to the server of the domain name.</td>
						<td>string</td>
					</tr>
					<tr>
						<td>server</td>
						<td>The server banner of the domain's IP address. For example: "nginx/1.16.0". Value will be "N/A" if unavailable.</td>
						<td>string</td>
					</tr>
					<tr>
						<td>content_type</td>
						<td>MIME type of URL's content. For example "text/html; charset=UTF-8". Value will be "N/A" if unavailable.</td>
						<td>string</td>
					</tr>
					<tr>
						<td>risk_score</td>
						<td>The IPQS risk score which estimates the confidence level for malicious URL detection. Risk Scores 85+ are high risk, while Risk Scores = 100 are confirmed as accurate.</td>
						<td>integer, 0 - 100</td>
					</tr>
					<tr>
						<td>status_code</td>
						<td>HTTP Status Code of the URL's response. This value should be "200" for a valid website. Value is "0" if URL is unreachable.</td>
						<td>integer</td>
					</tr>
					<tr>
						<td>page_size</td>
						<td>Total number of bytes to download the URL's content. Value is "0" if URL is unreachable.</td>
						<td>integer</td>
					</tr>
					<tr>
						<td>domain_rank</td>
						<td>Estimated popularity rank of website globally. Value is "0" if the domain is unranked or has low traffic.</td>
						<td>integer</td>
					</tr>
					<tr>
						<td>dns_valid</td>
						<td>The domain of the URL has valid DNS records.</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>suspicious</td>
						<td>Is this URL suspected of being malicious or used for phishing or abuse? Use in conjunction with the "risk_score" as a confidence level.</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>phishing</td>
						<td>Is this URL associated with malicious phishing behavior?</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>malware</td>
						<td>Is this URL associated with malware or viruses?</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>parking</td>
						<td>Is the domain of this URL currently parked with a for sale notice?</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>spamming</td>
						<td>Is the domain of this URL associated with email SPAM or abusive email addresses?</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>adult</td>
						<td>Is this URL or domain hosting dating or adult content?</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>category</td>
						<td>Website classification and category related to the content and industry of the site. Over 70 categories are available including "Video Streaming", "Trackers", "Gaming", "Privacy", "Advertising", "Hacking", "Malicious", "Phishing", etc. The value will be "N/A" if unknown.</td>
						<td>string</td>
					</tr>
					<tr>
						<td>domain_age</td>
						<td>
							<table>
								<thead>
									<tr>
										<th>Field</th>
										<th>Description</th>
										<th>Possible Values</th>
									</tr>
								</thead>
								<tbody>
									<tr>
										<td>human</td>
										<td>A human description of when this domain was registered. (Ex: 3 months ago)</td>
										<td>string or null</td>
									</tr>
									<tr>
										<td>timestamp</td>
										<td>The unix time since epoch when this domain was first registered. (Ex: 1568061634)</td>
										<td>integer</td>
									</tr>
									<tr>
										<td>iso</td>
										<td>The time this domain was registered in ISO8601 format (Ex: 2019-09-09T16:40:34-04:00)</td>
										<td>string</td>
									</tr>
								</tbody>
							</table>
						</td>
						<td>object</td>
					</tr>
					<tr>
						<td>message</td>
						<td>A generic status message, either success or some form of an error notice.</td>
						<td>string</td>
					</tr>
					<tr>
						<td>success</td>
						<td>Was the request successful?</td>
						<td>boolean</td>
					</tr>
					<tr>
						<td>request_id</td>
						<td>A unique identifier for this request that can be used to lookup the request details or send a postback conversion notice.</td>
						<td>string</td>
					</tr>
					<tr>
						<td>errors</td>
						<td>Array of errors which occurred while attempting to process this request.</td>
						<td>array of strings</td>
					</tr>
				</tbody>
			</table>
