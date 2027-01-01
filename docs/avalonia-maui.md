# Avalonia's .NET MAUI backend and Mauneo

*Checked on 1 January 2027 against `Avalonia.Controls.Maui` 11.0.0-rc.3.*

Both open an existing .NET MAUI app in a browser and keep its XAML and C#. They get there in different ways.

| | Mauneo | Avalonia.Controls.Maui |
| --- | --- | --- |
| In the browser | HTML elements | A canvas that Avalonia draws on |
| Runs on | Your ASP.NET Core server, or JavaScript in the browser (preview) | WebAssembly in the browser |
| Text that search engines can read in the first HTML | Server version: yes. Browser version: very little | No, a loading page comes first |
| Opens offline | No | Yes, once loaded |
| Linux desktop | No | Yes |
| Status | Server version released, browser version in preview | Release candidate |
| Price | Free to develop, from $599 a year per developer in production | Free, MIT |

**Pick Avalonia** for Linux desktop, offline use, or a free open-source library.
**Pick Mauneo** for a public website that should show up in search, for code and data that stay on your server, or when you don't want
visitors to download a WebAssembly runtime.

They can live side by side: both use the same MAUI pages, each from its own project.

The long version, with load times and sources: [Mauneo and Avalonia](https://mauneo.com/mauneo-vs-avalonia.html).
All the options: [Web support for .NET MAUI](web-support.md).
