Sometimes your data needs deep analysis, especially if you perform exploratory testing. 

Let's imagine that your application generated loads of requests and you need to overview only specific part of these requests.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_filter/not_filtered_data.png)

To filter all requests related to specific endpoint, just use the search box on the endpoint details page.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_filter/search_box.png)

Once you press "Go", the page will be automatically refreshed and it will contain only filtered results.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_filter/filtered_data.png)

Currently the requests will match filter criteria, if given search query will be found in:

* Request URL **OR**
* Request body **OR**
* Request cookie name **OR**
* Request cookie value **OR**
* Request header name **OR**
* Request header value