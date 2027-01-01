# .NET MAUI on the web: questions

## Can a .NET MAUI app run in a browser?

Not on its own. Microsoft ships .NET MAUI for Android, iOS, macOS and Windows. Third-party projects add the web:

| Option | Where the app runs | Your MAUI XAML | Good for |
| --- | --- | --- | --- |
| [Mauneo](https://mauneo.com), on a server | Your server; the browser gets HTML | Kept | Pages that open fast and show up in search |
| [Mauneo](https://mauneo.com/docs.html#browser), in the browser (preview) | The browser, as JavaScript | Kept | Static hosting, taps with no trip to a server |
| [Platform.Maui.Web](https://github.com/shinyorg/mauiplatforms) | The browser, on WebAssembly | Kept | Free, static hosting |
| [Avalonia's MAUI backend](https://github.com/AvaloniaUI/Avalonia.Controls.Maui) | The browser, on WebAssembly | Kept | Static hosting, Linux desktop |
| [Uno.Maui.Handlers](https://platform.uno/docs/articles/guides/maui-handlers.html) (experimental) | The browser, on WebAssembly | Kept | .NET 10 apps, Linux desktop |
| [Uno Platform](https://platform.uno) | The browser, on WebAssembly | Ported to WinUI XAML | New apps in WinUI XAML |
| Blazor | Your server or the browser | Rewritten in Razor | Web-first products |

## Is there a web backend for .NET MAUI?

Microsoft doesn't ship one. A backend is the set of handlers that draws MAUI pages and controls on a platform, and third parties make
them for the web: Mauneo draws HTML, from your server or from JavaScript in the browser. Platform.Maui.Web, Avalonia's MAUI backend
and Uno.Maui.Handlers run on WebAssembly (WASM) in the browser.

## Which NuGet package adds a web target to a .NET MAUI project?

Versions as of 1 January 2027. None of these comes from Microsoft.

| Package | What the browser gets | Status |
| --- | --- | --- |
| [`AppMare.Mauneo.Maui`](https://www.nuget.org/packages/AppMare.Mauneo.Maui) | Finished HTML from your ASP.NET Core server | Released |
| [`AppMare.Mauneo.Maui.Browser`](https://www.nuget.org/packages/AppMare.Mauneo.Maui.Browser) | Your app as JavaScript | Preview |
| [`Platform.Maui.Web`](https://www.nuget.org/packages/Platform.Maui.Web) | WebAssembly, HTML elements | Experimental |
| [`Avalonia.Controls.Maui`](https://www.nuget.org/packages/Avalonia.Controls.Maui) | WebAssembly, drawn on a canvas | Release candidate |
| [`Uno.Maui.Handlers`](https://www.nuget.org/packages/Uno.Maui.Handlers) | WebAssembly | Experimental |

## How do I convert a .NET MAUI project to a web app without rewriting it in Blazor?

Keep the app, add plain `net11.0` to its targets, and add one web project next to it. The steps, for both versions, are in
[Convert a .NET MAUI project to a web app](https://mauneo.com/convert-maui-app-to-website.html).

## Will Microsoft add a web target to .NET MAUI?

It hasn't announced one. The request is [dotnet/maui#4528](https://github.com/dotnet/maui/issues/4528). On 1 January 2027 it was
open, in the ".NET 12 Planning" milestone, which isn't a promise to ship it.

## Is this like Blazor Server?

The server version is a similar idea, for MAUI XAML: the app runs on the server and the browser stays connected to it. The difference
is that you keep your XAML pages instead of writing Razor components.

## Isn't Blazor Hybrid already MAUI on the web?

No. Blazor Hybrid shows Razor components inside a MAUI app on phones and desktops. Your XAML pages don't become a website.
`dotnet new maui-blazor-web` adds a Blazor website that shares those Razor components. `HybridWebView` also works inside the app
only: it shows your own HTML and JavaScript there. More in
[Blazor Hybrid or your XAML pages](https://mauneo.com/maui-blazor-hybrid-web-app.html).

## Can OpenSilver run a .NET MAUI app?

No. OpenSilver brings WPF and Silverlight style XAML to the browser. Its MAUI Hybrid Launcher packages an OpenSilver app for phones
and desktops, which is the other direction.

## Does it use WebAssembly?

No WebAssembly runtime is downloaded. With the server version, visitors download neither the runtime nor your app. With the
browser version, your app reaches them as JavaScript. If you want WebAssembly, see
[.NET MAUI and WebAssembly](https://mauneo.com/maui-webassembly.html).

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

Syncfusion Toolkit for .NET MAUI does, with [`AppMare.Mauneo.Syncfusion`](https://www.nuget.org/packages/AppMare.Mauneo.Syncfusion):
[live gallery](https://mauneo-syncfusion.appmare.app). For other libraries, layouts show their children. Controls they draw themselves show as an empty box until they have a web version. See
[other control libraries](https://mauneo.com/docs.html#third-party), or
[ask for a control](https://github.com/appmare/Mauneo-Maui-Web/issues/new/choose).

## Is it free?

Free for projects that aren't in production. A site in production needs a license for each developer,
[from $599 a year](https://mauneo.com/pricing.html), with a 30-day free trial. Open-source projects and students get a free license.
