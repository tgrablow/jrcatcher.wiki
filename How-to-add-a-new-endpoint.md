The simplest way to add a new endpoint is to visit an application root page and press "Add Listener" button. You will be provided with a simple input, where you can be free to choose an endpoint name in accordance with given validation rules. 

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_add_endpoint/add_listener.png)

After a new endpoint is added, it is already activated and able to receive requests. 

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_add_endpoint/listener_is_added.png)

If you want to observe an endpoint requests list, press the "View" button in actions menu. It will redirect you to an endpoint details page. That is how it looks like when no requests are caught yet. 

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_add_endpoint/endpoint_info_page_empty.png)

Let's send any dummy requests to our endpoint to check if it is active and accepting requests. 

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_add_endpoint/test_request.png)

First good sign - you've obtained the response with the message "Request is captured successfully" along with 200 OK response code.

Now you can press the "Refresh" button on the endpoint details page and observe an appearance of the newly caught request. All rows in this requests list are clickable and it gives you an opportunity to analyze logs more deeply.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_add_endpoint/endpoint_info_page_caught_request.png)

***
Possible next articles to read:
* [How to pause/resume endpoint listening](https://github.com/tpolishchuk/jrcatcher/wiki/How-to-pause-or-resume-endpoint-listening)
* [How to delete an endpoint](https://github.com/tpolishchuk/jrcatcher/wiki/How-to-delete-an-endpoint)