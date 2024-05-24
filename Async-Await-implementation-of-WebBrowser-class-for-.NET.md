# Async/Await implementation of WebBrowser class for .NET

Src: https://www.iditect.com/faq/csharp/asyncawait-implementation-of-webbrowser-class-for-net.html

The WebBrowser class in .NET Framework does not provide native support for asynchronous operations using async/await patterns. However, you can still achieve asynchronous behavior by using a combination of tasks and events. Here's an example of how you can implement an asynchronous wrapper for the WebBrowser class:
```
using System;
using System.Threading.Tasks;
using System.Windows.Forms;

public class AsyncWebBrowser
{
    private readonly WebBrowser webBrowser;
    private readonly TaskCompletionSource<bool> documentCompletedTaskSource;

    public AsyncWebBrowser()
    {
        webBrowser = new WebBrowser();
        documentCompletedTaskSource = new TaskCompletionSource<bool>();

        webBrowser.DocumentCompleted += WebBrowser_DocumentCompleted;
    }

    public async Task NavigateAsync(Uri url)
    {
        webBrowser.Navigate(url);
        await documentCompletedTaskSource.Task;
    }

    private void WebBrowser_DocumentCompleted(object sender, WebBrowserDocumentCompletedEventArgs e)
    {
        documentCompletedTaskSource.SetResult(true);
    }
}
```

In the above example, the AsyncWebBrowser class wraps the WebBrowser control and provides an asynchronous NavigateAsync method. The method navigates to the specified URL and waits for the DocumentCompleted event to signal the completion of the navigation.

The TaskCompletionSource<bool> object, documentCompletedTaskSource, is used to create a task that completes when the DocumentCompleted event is raised. Inside the NavigateAsync method, the browser is navigated to the specified URL, and the method awaits the Task from documentCompletedTaskSource.

When the DocumentCompleted event is fired, the WebBrowser_DocumentCompleted event handler is triggered. Inside the event handler, the SetResult method is called on the documentCompletedTaskSource to complete the associated task, allowing the NavigateAsync method to continue.

Here's an example usage of the AsyncWebBrowser class:
```
class Program
{
    static async Task Main()
    {
        AsyncWebBrowser browser = new AsyncWebBrowser();

        Uri url = new Uri("https://example.com");
        await browser.NavigateAsync(url);

        // Continue with other code after the navigation completes
    }
}
```
In the example usage, the Main method asynchronously navigates to a URL using the NavigateAsync method of the AsyncWebBrowser class. The program will wait for the navigation to complete before proceeding with any code that follows.

Please note that the WebBrowser control is designed for Windows Forms applications and may have limitations and compatibility issues when used in certain scenarios or UI frameworks. If you're developing for a different platform or using a different UI framework, consider exploring alternative approaches or libraries specifically designed for asynchronous web browsing.

## Examples
### Basic Async/Await WebBrowser Navigation
```
public async Task NavigateAsync(string url)
{
    WebBrowser webBrowser = new WebBrowser();
    TaskCompletionSource<bool> navigationCompleted = new TaskCompletionSource<bool>();

    webBrowser.DocumentCompleted += (sender, e) => navigationCompleted.SetResult(true);
    webBrowser.Navigate(url);

    await navigationCompleted.Task;
    // Continue with additional processing after navigation
}
```
Description: Implements basic asynchronous navigation using async/await with the DocumentCompleted event.

### Async/Await WebBrowser with TaskCompletionSource
```
public async Task<string> NavigateAndGetHtmlAsync(string url)
{
    WebBrowser webBrowser = new WebBrowser();
    TaskCompletionSource<string> htmlCompleted = new TaskCompletionSource<string>();

    webBrowser.DocumentCompleted += (sender, e) => htmlCompleted.SetResult(webBrowser.DocumentText);
    webBrowser.Navigate(url);

    return await htmlCompleted.Task;
}
```
Description: Navigates to a URL and asynchronously retrieves the HTML content using async/await with a TaskCompletionSource.

### Async/Await WebBrowser with Task.Run for Parallelism
```
public async Task<string> NavigateAndGetHtmlParallelAsync(string url)
{
    WebBrowser webBrowser = new WebBrowser();

    string html = await Task.Run(() =>
    {
        webBrowser.Navigate(url);
        while (webBrowser.ReadyState != WebBrowserReadyState.Complete) { Application.DoEvents(); }
        return webBrowser.DocumentText;
    });

    // Continue with additional processing after navigation
    return html;
}
```
Description: Uses Task.Run to run navigation on a separate thread for parallelism with async/await.

### Async/Await WebBrowser with TaskCompletionSource and Timeout
```
public async Task<string> NavigateWithTimeoutAsync(string url, int timeoutMilliseconds)
{
    WebBrowser webBrowser = new WebBrowser();
    TaskCompletionSource<string> htmlCompleted = new TaskCompletionSource<string>();

    webBrowser.DocumentCompleted += (sender, e) => htmlCompleted.SetResult(webBrowser.DocumentText);
    webBrowser.Navigate(url);

    Task<string> timeoutTask = Task.Delay(timeoutMilliseconds).ContinueWith(_ => "Navigation timed out");

    return await Task.WhenAny(htmlCompleted.Task, timeoutTask);
}
```
Description: Adds a timeout mechanism using Task.Delay and Task.WhenAny to handle navigation delays.

### Async/Await WebBrowser with Event Handler and SemaphoreSlim
```
private SemaphoreSlim semaphore = new SemaphoreSlim(1, 1);

public async Task<string> NavigateWithSemaphoreAsync(string url)
{
    WebBrowser webBrowser = new WebBrowser();
    TaskCompletionSource<string> htmlCompleted = new TaskCompletionSource<string>();

    webBrowser.DocumentCompleted += async (sender, e) =>
    {
        await semaphore.WaitAsync();
        try
        {
            htmlCompleted.SetResult(webBrowser.DocumentText);
        }
        finally
        {
            semaphore.Release();
        }
    };

    webBrowser.Navigate(url);
    return await htmlCompleted.Task;
}
```
Description: Ensures synchronization using SemaphoreSlim to handle concurrency in async/await navigation.

### Async/Await WebBrowser with Custom Task for Navigation
```
public async Task<string> CustomNavigateAsync(string url)
{
    WebBrowser webBrowser = new WebBrowser();
    Task<string> navigationTask = NavigateAsync(webBrowser, url);

    // Continue with additional processing before navigation completes
    string result = await navigationTask;

    // Continue with additional processing after navigation
    return result;
}

private Task<string> NavigateAsync(WebBrowser webBrowser, string url)
{
    TaskCompletionSource<string> navigationCompleted = new TaskCompletionSource<string>();

    webBrowser.DocumentCompleted += (sender, e) => navigationCompleted.SetResult(webBrowser.DocumentText);
    webBrowser.Navigate(url);

    return navigationCompleted.Task;
}
Description: Separates navigation logic into a custom task for reusability in async/await scenarios.

Async/Await WebBrowser with Download Progress

public async Task<string> NavigateWithDownloadProgressAsync(string url)
{
    WebBrowser webBrowser = new WebBrowser();
    TaskCompletionSource<string> htmlCompleted = new TaskCompletionSource<string>();

    webBrowser.Navigating += (sender, e) => { /* Handle navigating event */ };
    webBrowser.DownloadProgressChanged += (sender, e) => { /* Handle download progress event */ };
    webBrowser.DocumentCompleted += (sender, e) => htmlCompleted.SetResult(webBrowser.DocumentText);

    webBrowser.Navigate(url);
    return await htmlCompleted.Task;
}
Description: Incorporates download progress handling along with navigation in an async/await scenario.

Async/Await WebBrowser with Post-Load Processing

public async Task<string> NavigateWithPostLoadProcessingAsync(string url)
{
    WebBrowser webBrowser = new WebBrowser();
    TaskCompletionSource<string> htmlCompleted = new TaskCompletionSource<string>();

    webBrowser.DocumentCompleted += async (sender, e) =>
    {
        await Task.Delay(2000); // Simulate post-load processing
        htmlCompleted.SetResult(webBrowser.DocumentText);
    };

    webBrowser.Navigate(url);
    return await htmlCompleted.Task;
}
Description: Simulates post-load processing after the DocumentCompleted event in an async/await scenario.

Async/Await WebBrowser with Multiple Navigations

public async Task<string> MultipleNavigationsAsync(List<string> urls)
{
    WebBrowser webBrowser = new WebBrowser();
    TaskCompletionSource<string> htmlCompleted = new TaskCompletionSource<string>();

    webBrowser.DocumentCompleted += (sender, e) => htmlCompleted.SetResult(webBrowser.DocumentText);

    foreach (var url in urls)
    {
        webBrowser.Navigate(url);
        await htmlCompleted.Task;
        // Continue with additional processing after each navigation
    }

    return htmlCompleted.Task.Result;
}
Description: Performs multiple navigations sequentially and processes the result after each navigation.

Async/Await WebBrowser with Resource Cleanup

public async Task<string> NavigateWithResourceCleanupAsync(string url)
{
    using (WebBrowser webBrowser = new WebBrowser())
    {
        TaskCompletionSource<string> htmlCompleted = new TaskCompletionSource<string>();

        webBrowser.DocumentCompleted += (sender, e) => htmlCompleted.SetResult(webBrowser.DocumentText);
        webBrowser.Navigate(url);

        return await htmlCompleted.Task;
    }
}
```
Description: Ensures proper resource cleanup using using statement after the async/await operation.