In order to test the performance of application [LoadImpact](https://loadimpact.com/) service was used. The following user script was written: the user makes a request for the uniform resource locator [montoapp.herokuapp.com/](montoapp.herokuapp.com/). 

**Below is a graph that describes this script**
![](https://github.com/SergeiEensalu/Monto-Project-2019/blob/master/performance_overview.PNG)
**Terms**
* Response time - the aggregated response time for all queries
* VUs - concurrent users that are able to open multiple connections in parallel during a test; virtual Users constantly iterate through their user scenario until the test is over
* Request rate - scalability measure characterizing the throughput handled by a system

It can be seen from the graph that even with a large number of virtual users, the application responds to requests in milliseconds. For example, when there were 34 requests per second the response time was 147 ms. This result indicates that the application performance is good.

**Below is the script that was used for the analysis**
```js
import { group, sleep } from 'k6';
import http from 'k6/http';

// Version: 1.3
// Creator: Load Impact URL test analyzer

export let options = {
    stages: [
        {
            "duration": "3m0s",
            "target": 25
        }
    ],
    maxRedirects: 0,
    discardResponseBodies: true,
};

export default function() {

	group("page_1 - https://montoapp.herokuapp.com/", function() {
		let req, res;
		req = [{
			"method": "get",
			"url": "https://montoapp.herokuapp.com/",
			"params": {
				"headers": {
					"Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Host": "montoapp.herokuapp.com",
					"Accept-Language": "en-US",
					"Upgrade-Insecure-Requests": "1",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js",
			"params": {
				"headers": {
					"accept-encoding": "gzip, deflate",
					"accept-language": "en-US",
					"user-agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36",
					"accept": "*/*",
					"referer": "https://montoapp.herokuapp.com/"
				}
			}
		},{
			"method": "get",
			"url": "https://maxcdn.bootstrapcdn.com/bootstrap/3.4.0/js/bootstrap.min.js",
			"params": {
				"headers": {
					"accept-encoding": "gzip, deflate",
					"accept-language": "en-US",
					"user-agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36",
					"accept": "*/*",
					"referer": "https://montoapp.herokuapp.com/"
				}
			}
		},{
			"method": "get",
			"url": "https://use.fontawesome.com/releases/v5.11.2/js/all.js",
			"params": {
				"headers": {
					"accept-encoding": "gzip, deflate",
					"accept-language": "en-US",
					"user-agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36",
					"accept": "*/*",
					"referer": "https://montoapp.herokuapp.com/"
				}
			}
		},{
			"method": "get",
			"url": "https://montoapp.herokuapp.com/static/css/2.2fe3d1c8.chunk.css",
			"params": {
				"headers": {
					"Accept": "text/css,*/*;q=0.1",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://montoapp.herokuapp.com/",
					"Host": "montoapp.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://montoapp.herokuapp.com/static/css/main.a02488f7.chunk.css",
			"params": {
				"headers": {
					"Accept": "text/css,*/*;q=0.1",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://montoapp.herokuapp.com/",
					"Host": "montoapp.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://montoapp.herokuapp.com/static/js/2.edafd29a.chunk.js",
			"params": {
				"headers": {
					"Accept": "*/*",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://montoapp.herokuapp.com/",
					"Host": "montoapp.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		},{
			"method": "get",
			"url": "https://montoapp.herokuapp.com/static/js/main.b60cc048.chunk.js",
			"params": {
				"headers": {
					"Accept": "*/*",
					"Connection": "keep-alive",
					"Accept-Encoding": "gzip, deflate",
					"Referer": "https://montoapp.herokuapp.com/",
					"Host": "montoapp.herokuapp.com",
					"Accept-Language": "en-US",
					"User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/62.0.3183.0 Safari/537.36"
				}
			}
		}];
		res = http.batch(req);
		// Random sleep between 5s and 10s
		sleep(Math.floor(Math.random()*5+5));
	});

}
```