# Web support for .NET MAUI: every option

*Checked on 1 January 2027.*

Microsoft ships .NET MAUI for Android, iOS, macOS and Windows, and not for the web. To open an existing MAUI app in a browser you add a
web backend made by someone else. To share code without keeping the XAML, you use Blazor.

| Option | How it reaches the browser | Your XAML | Status | License |
| --- | --- | --- | --- | --- |
| [Mauneo](https://mauneo.com), server version | HTML from your ASP.NET Core server | Kept | Released | Commercial, free to develop |
| [Mauneo](https://mauneo.com/docs.html#browser), browser version | JavaScript files on any web host | Kept | Preview | Commercial, free to develop |
| [Platform.Maui.Web](https://github.com/shinyorg/mauiplatforms) | WebAssembly, HTML elements | Kept | Experimental | MIT |
| [Avalonia.Controls.Maui](https://github.com/AvaloniaUI/Avalonia.Controls.Maui) | WebAssembly, drawn on a canvas | Kept | Release candidate | MIT |
| [Uno.Maui.Handlers](https://platform.uno/docs/articles/guides/maui-handlers.html) | WebAssembly | Kept | Experimental, .NET 10 | Apache 2.0 |
| [Blazor Hybrid with a Blazor Web App](https://learn.microsoft.com/aspnet/core/blazor/hybrid/tutorials/maui-blazor-web-app) | Razor components | Rewritten in Razor | Released, from Microsoft | MIT |

## Which one to pick

- **A public website that people find through search:** the server version of Mauneo. The text is in the first HTML.
- **Static hosting and no server:** the browser version of Mauneo, or one of the WebAssembly backends.
- **Open source only:** Platform.Maui.Web, Avalonia or Uno.
- **It has to open offline:** a WebAssembly backend. Mauneo doesn't do that today.
- **Linux desktop too:** Avalonia or Uno.
- **A new app where the web comes first:** Blazor.

## Try it with Mauneo

```bash
dotnet new install AppMare.Mauneo.Templates
dotnet new mauneo -n MyApp
cd MyApp
dotnet run --project MyApp.Web
```

For an app you already have, follow [the steps in the README](../README.md#add-the-server-version-to-an-app-you-already-have).

More: [Avalonia's MAUI backend and Mauneo](avalonia-maui.md) · [full comparison](https://mauneo.com/compare.html). This page is written by
the makers of Mauneo. If something here is wrong or out of date, [open an issue](https://github.com/appmare/Mauneo-Maui-Web/issues/new/choose).
