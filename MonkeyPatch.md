## Getting the MonkeyPatch

an instance of `MonkeyPatch` can only be obtained through the `MonkeyPatcherFactory.GetMonkeyPatch()` method. The factory requires you to pass in the method you are going to test on. The patcher will scan the method and up to 5 layers below, to build a queue that it's then used to call the overridden methods. Optionally you can specify the `maxScanningDepth`, to modify how deep the patcher should scan.

## Basic Usage
The api is very similar to `Proxy<T>()`.

![BasicUsage](https://user-images.githubusercontent.com/81313844/156669485-a13a4b5a-572b-4d4b-af42-961f26e73c5d.jpg)

## Throwing

![Throwing](https://user-images.githubusercontent.com/81313844/156669759-e364c003-66ec-4e98-8921-52c56d734e1b.jpg)

## Callback

![Callback](https://user-images.githubusercontent.com/81313844/156669713-f48ed49a-a837-454c-8635-4c9c447515e1.jpg)

## Private Methods

![Private](https://user-images.githubusercontent.com/81313844/156669733-7b672ddb-e436-42c5-9f2f-44d501691929.jpg)

## Void Methods

![Void](https://user-images.githubusercontent.com/81313844/156669766-a82d1719-bec7-47a2-b167-2d67f74d7e19.jpg)

## Static Classes

![Static](https://user-images.githubusercontent.com/81313844/156669742-3f97c5ba-4343-4867-ae41-f0102f5c4aa5.jpg)

## Extension Methods

![ExtensionMethods](https://user-images.githubusercontent.com/81313844/156669725-10d90c78-c205-4b88-92c7-e98dc8014ccc.jpg)

## Async

For return type == `Task<T>`, simply wrap the result in `Task.FromResult()`. Ex. `()=> Task.FromResult(2)`
For return type == `Task`, simply wrap the result in `Task.CompletedTask`.

