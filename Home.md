Welcome to the **Scarlet.Extensions.Hosting.DirectN** wiki!

An unofficial implementation of `Microsoft.Extensions.Hosting` for [DirectN](https://github.com/smourier/DirectNAot) (Win32 / Direct2D) desktop applications. This library brings the power of the .NET Generic Host to DirectN, enabling dependency injection, configuration, logging, and hosted services in your desktop applications, **Native AOT compatible** end to end.

> This wiki describes **version 1**. Coming from WPF? See [Migrating from Extensions.Hosting.Wpf](14.-Migrating-from-Extensions.Hosting.Wpf-🔄).

## Key Features

- **Generic Host integration** for DirectN applications, with `Host.CreateApplicationBuilder` (`IHostApplicationBuilder`) or `Host.CreateDefaultBuilder` (`IHostBuilder`)
- **Native AOT**: every package is `IsAotCompatible` and verifies that its references are too
- **Components** created, initialized and disposed on the UI thread, with constructor injection
- **Predictable lifecycle**: the UI thread starts after every hosted service has started and stops before them, and startup failures surface from `host.Run()`
- **A reliable UI-thread `SynchronizationContext`**: works before the UI thread starts and inside modal loops, flows the caller's `ExecutionContext`, and never hangs or throws on shutdown
- **System tray icon** support with WinForms `NotifyIcon` behavior (optional extension)
- **Thread switching** between UI and background threads with `JoinableTaskFactory` and `AsyncLazy<T>` (optional extension)

## Table of Contents

1. [Introduction](1.-Introduction-📖)
2. [NuGet Packages](2.-NuGet-packages-📦)
3. [Getting Started](3.-Getting-started-🚀)
4. [Components](4.-Components-🧩)
5. [Application Options](5.-Application-options-⚙️)
6. [DirectN Lifetime](6.-DirectN-Lifetime-⏱️)
7. [Threading Extension](7.-Threading-extension-🧵)
8. [TrayIcon Extension](8.-TrayIcon-extension-🔔)
9. [Message Queue](9.-Message-queue-📬)
10. [Architecture & How It Works](10.-Architecture-&-How-it-works-📐)
11. [API Reference](11.-API-Reference-📚)
12. [Samples Overview](12.-Samples-overview-🧪)
13. [FAQ & Troubleshooting](13.-FAQ-&-Troubleshooting-❓)
14. [Migrating from Extensions.Hosting.Wpf](14.-Migrating-from-Extensions.Hosting.Wpf-🔄)

## Quick Links

- [GitHub Repository](https://github.com/ScarletKuro/Scarlet.Extensions.Hosting.DirectN)
- [NuGet Package](https://www.nuget.org/packages/Scarlet.Extensions.Hosting.DirectN/)
- [Changelog](https://github.com/ScarletKuro/Scarlet.Extensions.Hosting.DirectN/blob/main/CHANGELOG.md)
- [Samples](https://github.com/ScarletKuro/Scarlet.Extensions.Hosting.DirectN/tree/main/samples)
