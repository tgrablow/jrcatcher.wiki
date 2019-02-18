Let's imagine that you want to use a particular endpoint for several tests and you need to clean your database from recently caught requests at the end of the test.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_clear_endpoint/endpoint_info_page_many_requests.png)

For sure, you do not want to [delete](https://github.com/tpolishchuk/jrcatcher/wiki/How-to-delete-an-endpoint) an endpoint with all requests and [recreate](https://github.com/tpolishchuk/jrcatcher/wiki/How-to-add-a-new-endpoint) it from scratch. 

To clean a particular endpoint, just visit an endpoint details page and press 'Clear' button. After all requests data is deleted from the database, the page will be refreshed automatically.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_add_endpoint/endpoint_info_page_empty.png)

Let's try to verify whether an endpoint is still able to record requests:

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_clear_endpoint/test_get_request.png)
![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_clear_endpoint/endpoint_info_page_one_get_request.png)


