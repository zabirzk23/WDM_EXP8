### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE: 18.12.2026
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```
import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt


def convert_price_to_float(price):
    price = re.sub(r'[^\d.]', '', price)
    return float(price) if price else 0.0


def get_amazon_products(search_query):

    base_url = 'https://www.amazon.in'

    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) '
                      'AppleWebKit/537.36 (KHTML, like Gecko) '
                      'Chrome/142.0.0.0 Safari/537.36'
    }

    search_query = search_query.replace(' ', '+')
    url = f'{base_url}/s?k={search_query}'

    response = requests.get(url, headers=headers)

    products_data = []

    if response.status_code == 200:

        soup = BeautifulSoup(
            response.content,
            'html.parser'
        )

        products = soup.find_all(
            'div',
            {'data-component-type': 's-search-result'}
        )

        for product in products:

            name_tag = product.find('h2')

            price_tag = product.find(
                'span',
                class_='a-price-whole'
            )

            if name_tag and price_tag:

                products_data.append({
                    'Product': name_tag.get_text(strip=True),
                    'Price': price_tag.get_text(strip=True)
                })

    return sorted(
        products_data,
        key=lambda x: convert_price_to_float(x['Price'])
    )


# -----------------------------------------
# Main Program
# -----------------------------------------

search_query = input(
    'Enter product to search on Amazon: '
)

products = get_amazon_products(search_query)


if products:

    print("\nProducts found:")
    print("-" * 70)

    for product in products:

        print(
            f"Product: {product['Product']}"
        )

        print(
            f"Price: ₹{product['Price']}"
        )

        print("-" * 70)


    # -----------------------------------------
    # Prepare graph data
    # -----------------------------------------

    # Display only first 5 products
    products_to_plot = products[:5]

    product_names = [
        product['Product'][:25]
        for product in products_to_plot
    ]

    product_prices = [
        convert_price_to_float(product['Price'])
        for product in products_to_plot
    ]


    # -----------------------------------------
    # Horizontal Bar Chart
    # -----------------------------------------

    plt.figure(figsize=(10, 6))

    plt.barh(
        product_names,
        product_prices
    )

    plt.xlabel('Price')
    plt.ylabel('Product')

    plt.title(
        f'Products and their Prices on Amazon for '
        f'{search_query.capitalize()}'
    )

    plt.tight_layout()

    plt.show()


else:

    print('No products found.')

```

### Output:

<img width="1247" height="400" alt="image" src="https://github.com/user-attachments/assets/d8cfe974-9ba5-46a0-8cde-e300208afec3" />
<img width="1240" height="402" alt="image" src="https://github.com/user-attachments/assets/94e55376-d65c-4329-8e94-996919403d19" />
<img width="1240" height="407" alt="image" src="https://github.com/user-attachments/assets/62ca3718-8547-485b-bb65-5c9bc40ce645" />
<img width="1220" height="407" alt="image" src="https://github.com/user-attachments/assets/60384109-6015-48e8-9d49-add30ae91e42" />
<img width="1222" height="242" alt="image" src="https://github.com/user-attachments/assets/1691b4d7-dd8a-4a07-8877-de6bcfacd434" />

<img width="990" height="590" alt="image" src="https://github.com/user-attachments/assets/9d08f89d-ea0c-4f62-a3a4-f128db558837" />


### Result:
Thus,Web Scraping On E-commerce platform using BeautifulSoup is done .
