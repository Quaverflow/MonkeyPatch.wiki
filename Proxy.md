## Basic usage
Write your own method, however long, directly in the setup.

![BasicUsage](https://user-images.githubusercontent.com/81313844/156667867-cf4eca48-5bd0-425d-a7a7-52c14681fef9.jpg)

## Throwing

![Throwing](https://user-images.githubusercontent.com/81313844/156667922-79a99d10-a935-448d-b0ca-83bb2708a83d.jpg)

## Callback

![Callback](https://user-images.githubusercontent.com/81313844/156667940-82bafb0a-18ae-4475-ad6a-d59fd27448d4.jpg)

## Access Invocation parameters
We're able to get the invocation parameters as shown below.

![GetInvocation](https://user-images.githubusercontent.com/81313844/156668976-c24af3ec-32f2-4350-ab0a-57ac9998f3e3.jpg)

## Async

For return type == `Task<T>`, simply wrap the result in `Task.FromResult()`. Ex. `()=> Task.FromResult(2)`
For return type == `Task`, simply wrap the result in `Task.CompletedTask`.
