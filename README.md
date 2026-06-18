[Fashion United Marketplace Scraper](https://apify.com/newbs/Fashion-United-Marketplace-Scraper?fpr=data)

# Fashion-United Marketplace Scraper

This actor is designed to scrape job listings from the Fashion-United Marketplace.

## Other Job Scrapers ⚙️

- [RemoteOk Premium Job Scraper](https://apify.com/newbs/RemoteOk-Premium-Job-Scraper)
- [Craiglist Scraper Premium](https://apify.com/newbs/craiglist-scraper-premium)
- [Glassdoor Job Scraper](https://apify.com/newbs/Glassdoor-Job-Scraper)
- [Indeed Job Scraper](https://apify.com/newbs/Indeed-Job-Scraper)
- [Fashion-United Job Scraper](https://apify.com/newbs/Fashion-United-Job-Scraper)

## Input

The actor requires the following input:

- `job` (required) - The job role you're interested in.
- `country` (required) - The country where the job is located.
- `city` (optional) - The city of the job listing.
- `numberOfResults` (required) - Number of job listings you wish to retrieve.
- `proxy` (optional) - Proxy configuration details.

## Output

The actor outputs an array of objects. Each object represents a single job listing and contains details such as:

- `title`
- `salary`
- `country`
- `expiresAt`
- `insertedAt`
- `locales`
- `publishedAt`
- `slug`
- `teaser`
- `company.name`
- `company.logoUrls`
- `categories`
- `mergedProperties`
- and more below in the example output.

## Usage

1. Set up a task on Apify.
2. Configure the input parameters as per your requirement.
3. Run the task.
4. Once executed, the actor will fetch job listings based on your input and provide the output in the mentioned format.

### Example Input

```
{
    "job": "seller",
    "country": "United States",
    "city": "New York",
    "numberOfResults": 2
}
```

### Example Ouput

```
{
	"__typename": "ProductEdge",
	"node": {
		"__typename": "Product",
		"ageGroups": [
			"CHILDREN"
		],
		"brand": {
			"__typename": "Brand",
			"id": 132055,
			"name": "Name It"
		},
		"colors": [
			{
				"__typename": "Color",
				"id": 9,
				"name": "gray"
			}
		],
		"deliveryDays": {
			"__typename": "DeliveryDaysRange",
			"maximum": null
		},
		"id": 22512233,
		"images": [
			{
				"__typename": "ProductImage",
				"id": 24059838,
				"urls": [
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=10,width=42/https://pimg.fashionunited.com/29c885dcde98975db5a7c41846bc8ac24ecb6c38.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=312/https://pimg.fashionunited.com/29c885dcde98975db5a7c41846bc8ac24ecb6c38.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=624/https://pimg.fashionunited.com/29c885dcde98975db5a7c41846bc8ac24ecb6c38.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=1007/https://pimg.fashionunited.com/29c885dcde98975db5a7c41846bc8ac24ecb6c38.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=crop,format=auto,gravity=top,height=1,quality=70,width=100/https://pimg.fashionunited.com/29c885dcde98975db5a7c41846bc8ac24ecb6c38.jpg"
				]
			},
			{
				"__typename": "ProductImage",
				"id": 24059839,
				"urls": [
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=10,width=42/https://pimg.fashionunited.com/37ab56289f7ceb03538648392221fcc92f525d84.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=312/https://pimg.fashionunited.com/37ab56289f7ceb03538648392221fcc92f525d84.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=624/https://pimg.fashionunited.com/37ab56289f7ceb03538648392221fcc92f525d84.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=1007/https://pimg.fashionunited.com/37ab56289f7ceb03538648392221fcc92f525d84.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=crop,format=auto,gravity=top,height=1,quality=70,width=100/https://pimg.fashionunited.com/37ab56289f7ceb03538648392221fcc92f525d84.jpg"
				]
			},
			{
				"__typename": "ProductImage",
				"id": 24059840,
				"urls": [
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=10,width=42/https://pimg.fashionunited.com/e0b2f80d76d91925f354c832774276afd96bfa90.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=312/https://pimg.fashionunited.com/e0b2f80d76d91925f354c832774276afd96bfa90.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=624/https://pimg.fashionunited.com/e0b2f80d76d91925f354c832774276afd96bfa90.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=1007/https://pimg.fashionunited.com/e0b2f80d76d91925f354c832774276afd96bfa90.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=crop,format=auto,gravity=top,height=1,quality=70,width=100/https://pimg.fashionunited.com/e0b2f80d76d91925f354c832774276afd96bfa90.jpg"
				]
			},
			{
				"__typename": "ProductImage",
				"id": 24059841,
				"urls": [
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=10,width=42/https://pimg.fashionunited.com/e133cca8aca89ec6a858ae25be1a12d7ff812737.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=312/https://pimg.fashionunited.com/e133cca8aca89ec6a858ae25be1a12d7ff812737.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=624/https://pimg.fashionunited.com/e133cca8aca89ec6a858ae25be1a12d7ff812737.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=cover,format=auto,gravity=center,quality=70,width=1007/https://pimg.fashionunited.com/e133cca8aca89ec6a858ae25be1a12d7ff812737.jpg",
					"https://fashionunited.com/cdn-cgi/image/fit=crop,format=auto,gravity=top,height=1,quality=70,width=100/https://pimg.fashionunited.com/e133cca8aca89ec6a858ae25be1a12d7ff812737.jpg"
				]
			}
		],
		"materials": [],
		"name": "Back To The Future T-shirt",
		"orderQuantities": {
			"__typename": "OrderQuantityRange",
			"maximum": 1,
			"minimum": 1
		},
		"pricesWithCurrencies": [
			{
				"__typename": "PriceRangeWithCurrency",
				"currency": "EUR",
				"range": {
					"__typename": "PriceRange",
					"average": "14.2000000000000000",
					"maximum": "14.20",
					"minimum": "14.20"
				}
			}
		],
		"prints": [],
		"season": "STOCK",
		"sizes": [
			"134/140"
		],
		"sourceName": "Name it partnerize",
		"url": "https://fashionunited.com/companies/name-it"
	}
}
```

## Disclaimer

Please note that the use of this actor and any data obtained through its use is at your own risk. The developer of this actor is not responsible for any consequences resulting from the use of this actor and the data it generates. It is your responsibility to ensure that you comply with all applicable laws and regulations governing the use of such data.