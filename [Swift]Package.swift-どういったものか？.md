## Requirements

- Swift 5.4

## Description

Swiftがプログラミング言語として出て、5年ほどになるがようやくモジュール管理として  
扱うためのSwift Package Managerという仕組みが登場して新しい

そのSwift Package Managerとして肝となるのが `Package.swift` と言われる定義ファイルであり、  
Swiftでのモジュールとして体を成すために必要不可欠である

```swift
// swift-tools-version:5.3
// The swift-tools-version declares the minimum version of Swift required to build this package.

import PackageDescription

let package = Package(
    name: "Sample",
    platforms: [.macOS(.v11)],
    products: [
        .library(
            name: "Sample",
            targets: ["Sample"]),
    ],
    dependencies: [
        .package(name: "SampleModuleA", 
                 url: "https://github.com/***/SampleModuleA", 
                 Version(0,1,0) ..< Version(1,0,0)),
        .package(name: "SampleModuleB", 
                 url: "https://github.com/***/SampleModuleB", 
                 from: "0.5.0",
    ],
    targets: [
        .target(
            name: "TokamakHTMLFunctionBuilder",
            dependencies: [
                "SampleModuleA",
                "SampleModuleB"
            ]),
        .testTarget(
            name: "SampleTests",
            dependencies: ["Sample"]),
    ]
)

```