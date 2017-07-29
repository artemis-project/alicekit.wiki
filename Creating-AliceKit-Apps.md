This article will help you create a sample AliceKit app and go over the basic structure of an AliceKit app. This assumes that you have followed all previous tutorials to install AliceKit.

# A Sample AliceKit app
AliceKit simplifies the process of creating apps using Swift packages. These packages rely on Qlift, the API responsible for binding Qt and Swift together. The Swift package generally follows this structure:
```
Sources/
  / Main.swift
  / MainWindowController.swift
Package.swift
```

The ```Package.swift``` file is what calls and pulls Qlift from the system for development. It lists the required packages and also names the package. More information about Package.swift can be found on the [guide for Swift Package Manager](https://swift.org/package-manager/#conceptual-overview).

Previously: [&lsaquo; Install Qlift Systemwide](Install-Qlift-Systemwide)

Recommended: [AliceKit Style Guide](Style-Guide)