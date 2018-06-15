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