MockHttpClient  
https://gist.github.com/reyou/5a038bb2b219088264bec7180f8b944e

***

[Mocking HttpClient in unit tests](https://stackoverflow.com/questions/36425008/mocking-httpclient-in-unit-tests)

```
  private HttpClient GetHttpClient()
        {
            Mock<HttpClient> mockHttpClient = new Mock<HttpClient>();
            string content = "this is string content.";
            HttpResponseMessage httpResponseMessage = new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(content, Encoding.UTF8)
            };
            Task<HttpResponseMessage> httpResponseMessageTask = Task.FromResult(httpResponseMessage);
            mockHttpClient.Setup(q => q.SendAsync(It.IsAny<HttpRequestMessage>(), It.IsAny<CancellationToken>())).Returns(httpResponseMessageTask);
            return mockHttpClient.Object;
        }
```

```
public class MockHttpMessageHandler : HttpMessageHandler
        {
            protected override async Task<HttpResponseMessage> SendAsync(
                HttpRequestMessage request,
                CancellationToken cancellationToken)
            {
                var responseMessage = new HttpResponseMessage(HttpStatusCode.OK)
                {
                    Content = new StringContent("Content as string")
                };

                return await Task.FromResult(responseMessage);
            }
        }
```

```
 if (httpMessageHandler == null)
            {
                HttpMessageHandler handler = new HttpClientHandler();
                HttpClient = new HttpClient(handler);
            }
            else
            {
                HttpClient = new HttpClient(httpMessageHandler);
            }
```