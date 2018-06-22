The following items are high level improvements to the CDP4-IME that are planned to be implemented in the near future.

## Dotnet 4.5.2

The version of the .NET framework used by the CDP4-IME is `4.5.2`. This needs to be upgrade to a more recent version.

> Breaking changes are expected when upgrading.

## ReactiveUI

The CDP4-IME makes use of [ReactiveUI](https://reactiveui.net/) version 6.4.0. At the time of writing version 8+ is available. Version 8+ has support for NetStandard.

> Breaking changes are expected when upgrading.

## Prism

The CDP4-IME relies on the [PRISM 5](https://msdn.microsoft.com/en-us/library/gg406140.aspx) framework from Microsoft. At the time of writing [Prism 6](https://github.com/PrismLibrary/Prism) is available.

> Breaking changes are expected when upgrading.

## VS2017

CDP4-IME [[development|Development-Environment]] is done using VS2015. The complete solution needs to be moved to VS2017 and the .csproj files need to be updated to the VS2017 format.

> Breaking changes are expected when upgrading.

## Nunit

The unit tests in the CDP4-IME test projects rely on [NUnit](http://nunit.org/) version 2.6.4. The tet projeccts needs to be updated to version 3+

> Breaking changes are expected when upgrading.

## DevExpress

CDP4-IME relies on the [DevExpress WPF UI Controls](https://www.devexpress.com/Products/NET/Controls/WPF/) version 15.2.7. This needs to be updated to the current version.

> Breaking changes are expected when upgrading.