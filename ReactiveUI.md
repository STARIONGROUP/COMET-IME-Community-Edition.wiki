- using `CDP4Composition.Mvvm;` where ReactiveList is being used. Maybe remove `using ReactiveUI;` because it might not be necessary anymore.
- `using System.Windows.Interactivity;` to `using Microsoft.Xaml.Behaviors;`
- `using Microsoft.Practices.ServiceLocation;` to `using CommonServiceLocator;`
- Remove `ChangeTrackingEnabled = true`. Suspend notifications was not implemented anywhere and works differently in DynamicData.
- ReactiveCommandCreator
- Simple subscription in ReactiveCommandCreator.Create instead of separate Subscription()
- `ReactiveCommand<object>` => `ReactiveCommand<Unit, Unit>`
- ReactiveCommand<T, Unit>
- ReactiveList => Own implementation of several interfaces that wraps DynamicData
- Execute synchronous: `menuItemToRemove.ClosePanelsCommand.Execute(null);` => `((ICommand)menuItemToRemove.ClosePanelsCommand).Execute(default);` including extra namespace `using System.Windows.Input;`

`System.Windows.Interactivity` not available anymore => behavior in XAML =>  `xmlns:b="http://schemas.microsoft.com/xaml/behaviors"`

Execute a command in unit tests:
`vm.CancelCommand.Execute(null);` => `await vm.CancelCommand.Execute();`

Checking CanExecute in unit tests:
`Assert.IsFalse(vm.OkCommand.CanExecute(null));` => `Assert.IsFalse(((ICommand)vm.OkCommand).CanExecute(null));`

Checking DoesNotThrow in unit tests:
`Assert.DoesNotThrow(() => configViewModel.CloseCommand.Execute())` => `Assert.DoesNotThrowAsync(async () => await configViewModel.CloseCommand.Execute());`

Checking if ThrownExceptions works:
`await this.viewmodel.OkCommand.Execute()` does not work.
You need to use `Observable.Return(Unit.Default).InvokeCommand(this.viewmodel.OkCommand);` as performing Execute bypasses all internal ReactiveUI logic (like the CanExecute logic) and now also the ThrownExceptions system that should "swallow" errors and continue.
See also: https://github.com/reactiveui/ReactiveUI/issues/1356

Tests that already use .Execute(someParameter) will build, but probably fail during Execution.
Method should be an `async Task` and the `await` statement should be added: `await viewmodel.SelectAllCommand.Execute(true);`

Project file:
- <TargetFramework>net6.0-windows</TargetFramework>
- <UseWPF>true</UseWPF>
- <UseWindowsForms>true</UseWindowsForms>
- PackageReferences
    <PackageReference Include="CDP4Common-CE" Version="9.0.0-750-PR236" />
    <PackageReference Include="CDP4Dal-CE" Version="9.0.0-750-PR236" />
    <PackageReference Include="CDP4JsonSerializer-CE" Version="9.0.0-750-PR236" />
    <PackageReference Include="CDP4RequirementsVerification-CE" Version="9.0.0-750-PR236" />
    <PackageReference Include="CommonServiceLocator" Version="2.0.5" />
    <PackageReference Include="DevExpress.WindowsDesktop.CodeParser" Version="20.2.11" />
    <PackageReference Include="DevExpress.WindowsDesktop.Data" Version="20.2.11" />
    <PackageReference Include="DevExpress.WindowsDesktop.DataDesktop" Version="20.2.11" />
    <PackageReference Include="DevExpress.WindowsDesktop.Images" Version="20.2.11" />
    <PackageReference Include="DevExpress.WindowsDesktop.Mvvm" Version="20.2.11" />
    <PackageReference Include="DevExpress.WindowsDesktop.Wpf" Version="20.2.11" />
    <PackageReference Include="DevExpress.WindowsDesktop.Wpf.Themes.Seven" Version="20.2.11" />
    <PackageReference Include="ExceptionReporter" Version="5.0.0" />
    <PackageReference Include="Handlebars.Net" Version="2.0.2" />
    <PackageReference Include="System.Management" Version="6.0.0" />
    <PackageReference Include="System.Resources.Extensions" Version="6.0.0" />
    <PackageReference Include="ReactiveUI" Version="18.0.10" />
    <PackageReference Include="System.ComponentModel.Composition" Version="6.0.0" />
    <PackageReference Include="Microsoft.Xaml.Behaviors.Wpf" Version="1.1.39" />

    <PackageReference Include="ReactiveUI.WPF" Version="18.0.10" />
    or
    <PackageReference Include="reactiveui" Version="18.0.10" />

- Remove **<Reference Include="** Net Framework legacy stuff
- Remove Compile (xaml) statements

- For (DAL) plugins: be sure to exclude runtime Assets for assemblies referenced by Nuget packages that result in assemblies being written to Plugin\*pluginname* folder. also use `<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>` for IDal related plugins.