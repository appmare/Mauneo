# Mauneo: web support for .NET MAUI

**A web backend that runs your existing .NET MAUI app in the browser.**

[![NuGet](https://img.shields.io/nuget/v/AppMare.Mauneo.Maui?label=NuGet)](https://www.nuget.org/packages/AppMare.Mauneo.Maui)

Mauneo is a web backend for .NET MAUI: the handlers that draw a MAUI app's pages and controls as HTML, next to the Android, iOS,
Mac and Windows ones you already use. You keep your XAML, C# and view models, with no Blazor rewrite and no WebAssembly
(WASM) runtime, and choose where the app runs:

| | In the browser (preview) | On your server |
| --- | --- | --- |
| Package | [AppMare.Mauneo.Maui.Browser](https://www.nuget.org/packages/AppMare.Mauneo.Maui.Browser) | [AppMare.Mauneo.Maui](https://www.nuget.org/packages/AppMare.Mauneo.Maui) |
| What it does | `dotnet publish` turns the app into JavaScript files | the app runs on ASP.NET Core and sends HTML |
| You host | plain files, on any web host | an ASP.NET Core app |
| Search engines | read very little of it | read every page |
| Your code | goes to the visitor | stays on your server |

One app can be published both ways, and one license covers both. Neither downloads a WebAssembly runtime.

[Website](https://mauneo.com) · [Playground](https://mauneo.com/playground.html) · [Gallery](https://mauneo.com/gallery.html) · [Docs](https://mauneo.com/docs.html) · [FAQ](FAQ.md) ·
[Every web option for MAUI](docs/web-support.md) · [Mauneo and Avalonia](docs/avalonia-maui.md)

![The same .NET MAUI app in a desktop browser and a phone browser](docs/mauneo.png)

This repository is the place for questions, bug reports and [13 sample apps](#samples) with full source. Mauneo itself is a commercial,
closed-source package, so the library's source code isn't here.

## Start a new app

You need the .NET 11 SDK and the .NET MAUI workload (`dotnet workload install maui`).

```bash
dotnet new install AppMare.Mauneo.Templates
dotnet new mauneo -n MyApp
cd MyApp
dotnet run --project MyApp.Web
```

Open <http://localhost:5280>. It's free on localhost, with no key and no sign-up.

To have the browser version too:

```bash
dotnet new install AppMare.Mauneo.Templates::1.4.2-preview.5
dotnet new mauneo-browser -n MyApp.Browser --app ../MyApp/MyApp.csproj
cd MyApp.Browser
dotnet run        # http://localhost:5290, needs Node.js 22 or later
```

The steps for an app you already have, hosting and limits: [Browser version](https://mauneo.com/docs.html#browser).

## Add the server version to an app you already have

1. Add plain `net11.0` to your app's `TargetFrameworks`, and keep `OutputType` for the phone targets only:

   ```xml
   <TargetFrameworks>net11.0;net11.0-android;net11.0-ios</TargetFrameworks>
   <OutputType Condition="'$(TargetFramework)' != 'net11.0'">Exe</OutputType>
   ```

2. Next to the app's folder, not inside it, create the web project:

   ```bash
   dotnet new web -n MyApp.Web
   cd MyApp.Web
   dotnet add package AppMare.Mauneo.Maui
   dotnet add reference ../MyApp/MyApp.csproj
   ```

3. Let `CreateMauiApp` take an optional hook. The phone apps call it as before.

   ```csharp
   public static MauiApp CreateMauiApp(Action<MauiAppBuilder>? platform = null)
   {
       var builder = MauiApp.CreateBuilder();
       builder.UseMauiApp<App>();

       platform?.Invoke(builder);
       return builder.Build();
   }
   ```

4. Map the app in the web project's `Program.cs`:

   ```csharp
   using Mauneo.Hosting;
   using MyApp;

   var app = WebApplication.CreateBuilder(args).Build();
   app.MapMauneo(() => MauiProgram.CreateMauiApp(b => b.UseMauneo()));
   app.Run();
   ```

5. Copy the app's images and fonts to the website, in `MyApp.Web.csproj`:

   ```xml
   <ItemGroup>
     <None Include="..\MyApp\Resources\**" CopyToOutputDirectory="PreserveNewest"
           Link="Resources\%(RecursiveDir)%(Filename)%(Extension)" />
   </ItemGroup>
   ```

Then `dotnet run --urls http://localhost:5280`. The
[full guide](https://mauneo.com/convert-maui-app-to-website.html) covers what carries over and what to check.

## Samples

| Sample | What it shows |
| --- | --- |
| [Mauneo-Starter](https://github.com/appmare/Mauneo-Starter) | `dotnet new maui` plus a web project, one commit per step |
| [Mauneo-Starter-SingleProject](https://github.com/appmare/Mauneo-Starter-SingleProject) | The same app in one project |
| [Mauneo-CoffeeShop](https://github.com/appmare/Mauneo-CoffeeShop) | A small site: navbar, page addresses, search-engine tags, SQLite on the server, Dockerfile |

Open-source MAUI apps by other people, running in the browser with one web project added:

| App | Original | Live |
| --- | --- | --- |
| [MauiPlanets](https://github.com/appmare/MauiPlanets-Mauneo) | [naweed](https://github.com/naweed/MauiPlanets) | [Open](https://live.mauiweb.appmare.com/planets) |
| [MauiScientificCalculator](https://github.com/appmare/MauiScientificCalculator-Mauneo) | [naweed](https://github.com/naweed/MauiScientificCalculator) | [Open](https://live.mauiweb.appmare.com/scicalc) |
| [Weather '21](https://github.com/appmare/WeatherTwentyOne-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/weather) |
| [BugSweeper](https://github.com/appmare/BugSweeper-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/bugsweeper) |
| [Calculator](https://github.com/appmare/Calculator-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/calculator) |
| [RPN Calculator](https://github.com/appmare/RpnCalculator-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/rpncalc) |
| [Tip Calculator](https://github.com/appmare/TipCalc-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/tipcalc) |
| [Game of Life](https://github.com/appmare/GameOfLife-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/gameoflife) |
| [Word Puzzle](https://github.com/appmare/WordPuzzle-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/wordpuzzle) |
| [What to Eat](https://github.com/appmare/WhatToEat-Mauneo) | Microsoft | [Open](https://live.mauiweb.appmare.com/whattoeat) |

## Packages

| Package | Adds |
| --- | --- |
| [`AppMare.Mauneo.Maui`](https://www.nuget.org/packages/AppMare.Mauneo.Maui) | The server version: runs a MAUI app as a website on ASP.NET Core |
| [`AppMare.Mauneo.Maui.Browser`](https://www.nuget.org/packages/AppMare.Mauneo.Maui.Browser) | The browser version (preview): publishes a MAUI app as JavaScript, for any static host |
| [`AppMare.Mauneo.Controls`](https://www.nuget.org/packages/AppMare.Mauneo.Controls) | For your MAUI app: page addresses, search-engine tags and the website navbar |
| [`AppMare.Mauneo.Toolkit`](https://www.nuget.org/packages/AppMare.Mauneo.Toolkit) | .NET MAUI Community Toolkit |
| [`AppMare.Mauneo.SkiaSharp`](https://www.nuget.org/packages/AppMare.Mauneo.SkiaSharp) | SkiaSharp views |
| [`AppMare.Mauneo.FFImageLoading`](https://www.nuget.org/packages/AppMare.Mauneo.FFImageLoading) | FFImageLoading.Maui |
| [`AppMare.Mauneo.Mopups`](https://www.nuget.org/packages/AppMare.Mauneo.Mopups) | Mopups popup pages |
| [`AppMare.Mauneo.Audio`](https://www.nuget.org/packages/AppMare.Mauneo.Audio) | Plugin.Maui.Audio |
| [`AppMare.Mauneo.Maps`](https://www.nuget.org/packages/AppMare.Mauneo.Maps) | MAUI Maps, with OpenStreetMap or Google Maps |
| [`AppMare.Mauneo.Syncfusion`](https://www.nuget.org/packages/AppMare.Mauneo.Syncfusion) | Syncfusion Toolkit for .NET MAUI: charts, calendar, pickers and more ([live gallery](https://mauneo-syncfusion.appmare.app)) |
| [`AppMare.Mauneo.Templates`](https://www.nuget.org/packages/AppMare.Mauneo.Templates) | `dotnet new mauneo` |

Mauneo was called MauiWeb until December 2026. If you have `AppMare.MauiWeb` or `AppMare.Mauneo`, move to
`AppMare.Mauneo.Maui`.

## When to pick something else

- **It has to open offline.** Neither version of Mauneo does that today. Static hosting is fine with the browser version.
- **You want an open-source library.** [Platform.Maui.Web](https://github.com/shinyorg/mauiplatforms),
  [Avalonia's MAUI backend](https://github.com/AvaloniaUI/Avalonia.Controls.Maui) and
  [Uno.Maui.Handlers](https://platform.uno/docs/articles/guides/maui-handlers.html) run MAUI apps in the browser on WebAssembly.
  See [.NET MAUI and WebAssembly](https://mauneo.com/maui-webassembly.html).
- **Your app needs SkiaSharp or SQLite and you want no server.** The browser version doesn't run native libraries yet. The server
  version does.
- **You're starting fresh and the web is the main product.** Blazor is a good choice.
- **Your app keeps per-user data in `static` fields.** On the server version, visitors share one process by default, so read
  [session isolation](https://mauneo.com/docs.html#isolation) before you go live.
- **You depend on native SDKs or third-party drawn controls.** They need a web version. Try your app on localhost first.

The [comparison page](https://mauneo.com/compare.html) puts the options side by side, and each one has a page of its own:
[Platform.Maui.Web](https://mauneo.com/mauneo-vs-platform-maui-web.html), [Avalonia](https://mauneo.com/mauneo-vs-avalonia.html),
[Uno Platform](https://mauneo.com/mauneo-vs-uno.html) and [Blazor Hybrid](https://mauneo.com/maui-blazor-hybrid-web-app.html).

## Price

Free for projects that aren't in production: get your key at [mauneo.com/account](https://mauneo.com/account.html). A site in production needs a paid
license for each developer, [from $599 a year](https://mauneo.com/pricing.html), with a 30-day free trial. Open-source projects and students get one free.

## Questions and bugs

[Open an issue](https://github.com/appmare/Mauneo-Maui-Web/issues/new/choose). For a bug, a small page that shows the problem helps the most.
Orders and license keys: contact@mauneo.com.

The samples are MIT. Mauneo itself is under the [Mauneo license](LICENSE.txt). It is made by
[AppMare](https://appmare.com) and isn't affiliated with Microsoft.
