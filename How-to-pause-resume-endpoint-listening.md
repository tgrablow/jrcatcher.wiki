As you [remember](https://github.com/tpolishchuk/jrcatcher/wiki/How-to-add-a-new-endpoint), all endpoints are created in 'active' state to be ready to catch messages as early as possible. 

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_add_endpoint/listener_is_added.png)
![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_pause_resume_endpoint/endpoint_info_page_1_request.png)

Once you press 'Pause' button on the endpoint details page or in actions menu on the root page, an endpoint listener will pause writing caught requests to database.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_pause_resume_endpoint/listener_is_paused.png)

Let's try to send a request to a paused endpoint.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_pause_resume_endpoint/test_request_paused_endpoint.png)

In result you will obtain an errored response and request will not be recorded. 

To resume listening, press 'Resume' button on the endpoint details page or in actions menu on the root page.