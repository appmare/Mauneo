# .NET MAUI on the web: questions

## Can a .NET MAUI app run in a browser?

Not on its own. Microsoft ships .NET MAUI for Android, iOS, macOS and Windows. Third-party projects add the web:

| Option | Where the app runs | Your MAUI XAML | Good for |
| --- | --- | --- | --- |
| [Mauneo](https://mauneo.com), on a server | Your server; the browser gets HTML | Kept | Pages that open fast and show up in search |
| [Mauneo](https://mauneo.com/docs.html#browser), in the browser (preview) | The browser, as JavaScript | Kept | Static hosting, taps with no trip to a server |
| [Platform.Maui.Web](https://github.com/shinyorg/mauiplatforms) | The browser, on WebAssembly | Kept | Free, static hosting |
| [Avalonia's MAUI backend](https://github.com/AvaloniaUI/Avalonia.Controls.Maui) | The browser, on WebAssembly | Kept | Static hosting, Linux desktop |
| [Uno Platform](https://platform.uno) | The browser, on WebAssembly | Ported to WinUI XAML | New apps in WinUI XAML |
| Blazor | Your server or the browser | Rewritten in Razor | Web-first products |

## Will Microsoft add a web target to .NET MAUI?

It hasn't announced one. The request is [dotnet/maui#4528](https://github.com/dotnet/maui/issues/4528). On 17 December 2026 it was
open, in the ".NET 12 Planning" milestone, which isn't a promise to ship it.

## Is this like Blazor Server?

The server version is a similar idea, for MAUI XAML: the app runs on the server and the browser stays connected to it. The difference
is that you keep your XAML pages instead of writing Razor components.

## Isn't Blazor Hybrid already MAUI on the web?

No. Blazor Hybrid shows Razor components inside a MAUI app on phones and desktops. Your XAML pages don't become a website.

## Does it use WebAssembly?

No WebAssembly runtime is downloaded. With the server version, visitors download neither the runtime nor your app. With the
browser version, your app reaches them as JavaScript.

## Does it work offline?

No. The server version needs a connection all the time. The browser version handles taps on its own once it is open, but
does not open without a connection.

## Do my Android and iOS apps change?

They build from the same project as before. You add a `net11.0` target and one optional parameter to `CreateMauiApp`.

## Can search engines read the pages?

With the server version, yes. The text is in the first HTML. Page addresses, titles and descriptions are set from your app: see
[search engines](https://mauneo.com/docs.html#seo). They read very little of a site made with the browser version.

## Which versions do I need?

.NET 11 and .NET MAUI 11. The server version needs a host that runs ASP.NET Core with WebSockets, such as Azure App
Service, Google Cloud Run or a Linux server. The browser version needs any host for plain files, and Node.js 22 or later on the
computer that publishes.

## Can I use it with Xamarin.Forms?

Move the app to .NET MAUI first.

## Do Syncfusion and other control libraries work?

Their layouts show their children. Controls they draw themselves show as an empty box until they have a web version. See
[other control libraries](https://mauneo.com/docs.html#third-party), or
[ask for a control](https://github.com/appmare/Mauneo/issues/new/choose).

## Is it free?

Free for building and testing on localhost and private hosts. A live domain is
[from $249 a year](https://mauneo.com/pricing.html). Open-source projects and students get a free license.
