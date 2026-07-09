[Bilweb Scraper](https://apify.com/lexis-solutions/bilweb-scraper?fpr=data)

![banner](https://images.apifyusercontent.com/TlB-WdqU-fqUFooFi2-P4BNkf46o-GLPvYXoz2Ny3so/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby82UnpESGdnVi9TY3JlZW5zaG90LTIwMjYtMDItMTUtYXQtNy0wNy00My1QTS5wbmc.webp)

Scrape vehicle listings from **Bilweb.se**, Sweden's automotive marketplace for new and used cars, caravans, motorhomes, motorcycles, and ATVs.

## Key Features

- Extracts detailed vehicle data: price, brand, model, year, mileage, fuel type, transmission, color, VIN, and more
- Scrapes seller information including name, URL, and address
- Collects all listing images
- Supports both search/listing pages and individual vehicle detail pages
- Configurable result limits per start URL with `maxItems`
- Handles pagination automatically across search results

## Who Is This Actor For

- **Automotive market analysts** tracking pricing trends across the Swedish car market
- **Car dealerships** monitoring competitor listings and market positioning
- **Data scientists** building datasets for vehicle valuation models
- **Researchers** studying the Swedish automotive marketplace

## Input

| Parameter | Type | Description |
| --- | --- | --- |
| `startUrls` | Array | URLs to scrape — search pages or individual vehicle detail pages from bilweb.se |
| `maxItems` | Integer | Maximum number of listings to scrape per start URL. Set to `0` for unlimited. Default: `5` |
| `proxyConfiguration` | Object | Proxy settings. Default: no proxy |

### Example Input

```
{
    "startUrls": [
        {
            "url": "https://bilweb.se/sok?offset=0&limit=30&order_by=timestamp&order=desc&type=1&brand=514&have_mrf_association=&query=&price_min=10000&price_max=495000&year_min=&year_max=&property_mileage_min=&property_mileage_max=&region="
        }
    ],
    "maxItems": 5
}
```

## Output

Each scraped vehicle listing includes:

| Field | Description |
| --- | --- |
| `title` | Full listing title |
| `url` | Direct link to the listing |
| `price` | Price in SEK |
| `priceExclVat` | Price excluding VAT (if available) |
| `monthlyCost` | Estimated monthly financing cost |
| `condition` | New or Used |
| `brand` | Vehicle brand (e.g., Tesla, Volvo) |
| `model` | Vehicle model |
| `vehicleConfiguration` | Trim/configuration |
| `bodyType` | Body type (SUV, Sedan, etc.) |
| `year` | Model year |
| `mileage` | Odometer reading |
| `color` | Exterior color |
| `fuelType` | Fuel type (Electric, Diesel, etc.) |
| `transmission` | Transmission type |
| `vin` | Vehicle Identification Number |
| `registrationNumber` | Swedish registration number |
| `numberOfOwners` | Number of previous owners |
| `firstRegistrationDate` | First registration date |
| `fuelConsumption` | Fuel consumption |
| `manufacturingMonth` | Manufacturing month |
| `co2` | CO2 emissions |
| `location` | Seller location |
| `description` | Full listing description |
| `images` | Array of image URLs |
| `sellerName` | Seller/dealer name |
| `sellerUrl` | Seller profile URL |
| `sellerAddress` | Seller address |

### Example Output

```
{
    "title": "Tesla Model Y Long Range AWD Autopilot Pano 2023, SUV",
    "url": "https://bilweb.se/stockholms-lan/tesla-model-y-long-range-awd-autopilot-pano-2023-suv-12345678",
    "price": 389000,
    "priceCurrency": "SEK",
    "priceExclVat": null,
    "monthlyCost": "3 995 kr/mån",
    "condition": "Used",
    "brand": "Tesla",
    "model": "Model Y",
    "vehicleConfiguration": "Long Range AWD",
    "bodyType": "SUV",
    "year": "2023",
    "mileage": "15000",
    "color": "Svart",
    "fuelType": "El",
    "transmission": "Automat",
    "vin": "5YJ3E7EB1PF000000",
    "registrationNumber": "ABC 123",
    "numberOfOwners": "1",
    "firstRegistrationDate": "2023-03-15",
    "fuelConsumption": null,
    "manufacturingMonth": "2023-02",
    "co2": "0 g/km",
    "location": "Stockholm",
    "description": "Tesla Model Y Long Range med Autopilot, panoramatak och dragkrok...",
    "images": [
        "https://bilweb.se/images/12345678/1.jpg"
    ],
    "sellerName": "Bilhandlare AB",
    "sellerUrl": "https://bilweb.se/bilhandlare-ab",
    "sellerAddress": "Bilgatan 1, 111 22 Stockholm"
}
```

---

👀 **Need help or want a custom solution?**

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom data extraction projects.

Contact us via [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

Image credit: [bilweb.se](https://www.bilweb.se/)